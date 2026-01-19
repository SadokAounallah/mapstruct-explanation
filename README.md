# MapStruct Mapping Resolution Logic

This document visualizes the exact logic used by `MappingResolverImpl.getTargetAssignment` to determine how to map a source type to a target type.

## Flowchart

```mermaid
flowchart TD
    Start([Start Resolution]) --> CheckSelectionCriteria{SelectionCriteria != null?}
    CheckSelectionCriteria -- No --> NullResult([Return NULL])
    CheckSelectionCriteria -- Yes --> Step1_MappingMethod

    %% STEP 1: MAPPING METHOD
    subgraph Step1 [1. Custom/Available Mapping Methods]
        direction TB
        Step1_MappingMethod{allowMappingMethod?}
        Step1_MappingMethod -- Yes --> FindMM[Find Matching Mapping Methods]
        FindMM --> MMFound{Method Found?}
        MMFound -- Yes --> ReturnMM([Return Method Assignment])
        MMFound -- No --> Step2_Direct
        Step1_MappingMethod -- No --> Step2_Direct
    end

    %% STEP 2: DIRECT ASSIGNMENT
    subgraph Step2 [2. Direct Assignment]
        direction TB
        Step2_Direct{allowDirect?}
        Step2_Direct -- Yes --> CheckAssignable{Types Assignable?}
        CheckAssignable -- Yes --> ReturnDirect([Return Direct Assignment])
        CheckAssignable -- No --> Step3_Conversion
        Step2_Direct -- No --> Step3_Conversion
    end

    %% STEP 3: TYPE CONVERSION
    subgraph Step3 [3. Type Conversion]
        direction TB
        Step3_Conversion{allowConversion?}
        Step3_Conversion -- Yes --> CheckNoQualifiers1{Has Qualifiers?}
        CheckNoQualifiers1 -- Yes --> Step4_2Step
        CheckNoQualifiers1 -- No --> FindConversion[Find Conversion]
        FindConversion --> ConvFound{Conversion Found?}
        ConvFound -- Yes --> ReturnConv([Return Conversion Assignment])
        ConvFound -- No --> CheckBuiltIn[Find BuiltIn Method]
        CheckBuiltIn --> BuiltInFound{BuiltIn Found?}
        BuiltInFound -- Yes --> ReturnBuiltIn([Return BuiltIn Assignment])
        BuiltInFound -- No --> Step4_2Step
        Step3_Conversion -- No --> Step4_2Step
    end

    %% STEP 4: 2-STEP COMPLEX MAPPING
    subgraph Step4 [4. Complex 2-Step Mapping]
        direction TB
        Step4_2Step{allow2Steps?}
        Step4_2Step -- No --> Step5_Forging
        Step4_2Step -- Yes --> TryMM[Try Method -> Method]
        TryMM --> MMSuccess{Success?}
        MMSuccess -- Yes --> ReturnMMMM([Return Method->Method])
        MMSuccess -- No --> CheckConv2[allowConversion?]
        CheckConv2 -- No --> Step5_Forging
        
        CheckConv2 -- Yes --> TryMC[Try Method -> Conversion]
        TryMC --> MCSuccess{Success?}
        MCSuccess -- Yes --> ReturnMC([Return Method->Conversion])
        MCSuccess -- No --> TryCM[Try Conversion -> Method]
        TryCM --> CMSuccess{Success?}
        CMSuccess -- Yes --> ReturnCM([Return Conversion->Method])
        CMSuccess -- No --> Step5_Forging
    end

    %% STEP 5: FORGING
    subgraph Step5 [5. Fallback / Forging]
        direction TB
        Step5_Forging{Has Qualifiers?}
        Step5_Forging -- Yes --> PrintQualMsg([Report Qualifier Error])
        Step5_Forging -- No --> CheckAllowForging{allowMappingMethod?}
        CheckAllowForging -- Yes --> Forge[Forge/Generate Iterable Mapping]
        Forge --> ReturnForge([Return Forged Assignment])
        CheckAllowForging -- No --> FinalNull([Return NULL])
    end
```

## Definition of Rules

This table defines exactly how the "gatekeeper" methods (`allow...`) are evaluated.

| Gatekeeper Method | Layman Translation | Technical Rule (Logic) |
| :--- | :--- | :--- |
| **`allowMappingMethod()`** | **"Can I use a custom method?"** | The `SelectionCriteria` object exists **AND** <br> (`MappingControl` is NOT defined **OR** `MappingControl` explicitly enables `MAPPING_METHOD`) |
| **`allowDirect()`** | **"Can I just copy it?"** | The `SelectionCriteria` object exists **AND** <br> (`MappingControl` is defined AND enables `DIRECT`) <br> **OR** <br> (Source/Target types are primitive, wrapping, enum, Java Lang types, or matching Arrays) |
| **`allowConversion()`** | **"Can I convert types?"** | The `SelectionCriteria` object exists **AND** <br> (`MappingControl` is NOT defined **OR** `MappingControl` explicitly enables `BUILT_IN_CONVERSION`) |
| **`allow2Steps()`** | **"Can I chain steps?"** | The `SelectionCriteria` object exists **AND** <br> (`MappingControl` is NOT defined **OR** `MappingControl` explicitly enables `COMPLEX_MAPPING`) |

### Key Takeaways
*   **Permissions are strictly hierarchical**: If you provide a custom `@MappingControl` annotation that only allows `DIRECT`, then `allowMappingMethod`, `allowConversion`, and `allow2Steps` will all return `false`, forcing MapStruct to only look for direct assignments.
*   **The Default**: If no `@MappingControl` is present on the method/mapper, the `MappingControl` object in criteria is `null`. In this case, **ALL** strategies are allowed (Method, Conversion, 2-Step) by default.

## Component Breakdown

### 1. SelectionCriteria
**"The Context Holder"**

`SelectionCriteria` is the object passed around during the mapping process. It represents the *requirements* for the specific mapping being resolved right now.

*   **Role**: It acts as the container for all constraints.
*   **What it holds**:
    *   **MappingControl**: The specific permissions for this mapping (see below).
    *   **Qualifiers**: Any annotations (like `@Named("custom")`) that must match.
    *   **Preference**: Whether to prefer "Update" methods or "Create" methods (`preferUpdateMapping`).
*   **In Action**: When `MappingResolverImpl` wants to know "Can I use a type conversion here?", it asks `SelectionCriteria.isAllowConversion()`.

### 2. MappingControl
**"The Configuration"**

`MappingControl` sets the rules. It corresponds directly to annotations like `@DeepClone` or custom `@MappingControl` annotations you place on your mappers.

*   **Role**: Defines which of the 4 strategies are legally allowed.
*   **Flags**:
    *   `allowDirect`: Can I just assign `target = source`?
    *   `allowTypeConversion`: Can I use a built-in conversion (e.g., `String.valueOf()`)?
    *   `allowMappingMethod`: Can I call another mapping method (e.g., `mapDtoToEntity(dto)`)?
    *   `allow2Steps`: Can I chain two things together (e.g., `map( convert( source ) )`)?

### 3. The Gatekeeper Methods
These methods in `MappingResolverImpl` use the components above to make the final decision.

| Method | Logic | What it means for you |
| :--- | :--- | :--- |
| **`allowDirect()`** | Checks `MappingControl.allowDirect` **OR** if types are "obvious" (primitives, wrappers, same-types). | Even if you disable everything, MapStruct will still assume `int` -> `int` is allowed unless you block it. |
| **`allowMappingMethod()`** | Checks `MappingControl.allowMappingMethod`. | If `false`, MapStruct ignores all your custom methods for this specific field. |
| **`allowConversion()`** | Checks `MappingControl.allowTypeConversion`. | If `false`, it won't magically turn `int` to `String` or `Date` to `String`. |
| **`allow2Steps()`** | Checks `MappingControl.allow2Steps`. | If `false`, it disables "complex" paths. This is often disabled to prevent infinite recursion or performance issues. |

## Scenarios & Examples

### 1. Direct Assignment
*   **Logic**: No transformation needed.
*   **Example**: Mapping `String name` to `String name`.
```java
// Source
public class Source { public String name; }
// Target
public class Target { public String name; }

// Resulting Code
target.setName( source.getName() );
```

### 2. Mapping Method
*   **Logic**: Uses a custom method defined in a Mapper.
*   **Example**: Mapping `UserDto` to `UserEntity` using a custom method.
```java
@Mapper
public interface UserMapper {
    // This allows MapStruct to use this method anytime it sees UserDto -> UserEntity
    UserEntity dtoToEntity(UserDto dto);
}
```

### 3. Type Conversion
*   **Logic**: Uses a built-in Java conversion (primitive to wrapper, toString, Parse, etc.).
*   **Example**: Mapping `int age` to `String age`.
```java
// Source: int age = 20;
// Target: String age;

// Resulting Code (Built-in conversion)
target.setAge( String.valueOf( source.getAge() ) );
```

### 4. 2-Step Complex Mapping
*   **Logic**: Chains a conversion and a method (or method and method) together.
*   **Example**: Mapping `String userId` to `UserEntity`.
    1.  Convert `String` -> `UUID` (Built-in conversion)
    2.  Map `UUID` -> `UserEntity` (Custom lookup method)
```java
@Mapper
public interface UserMapper {
    // Step 2: Custom method
    default UserEntity lookupUser(UUID id) {
        return repository.findById(id);
    }
}

// Resulting Code (2-Step)
// MapStruct sees String -> UserEntity. It finds:
// 1. String -> UUID (Conversion)
// 2. UUID -> UserEntity (Method)
target.setUser( lookupUser( UUID.fromString( source.getUserId() ) ) );
```
