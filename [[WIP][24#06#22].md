# Agenda
* Observer
* Strategy


# Key Terms

## Design Patterns
> General, reusable and reliable solution to common problems

## Creational Design Patterns
> Creational design patterns provide various object creation mechanisms, which increase flexibility and reuse of existing code.

**[Update]**

### Example

Use the builder pattern to create immutable objects with fluent interfaces.

Create a data model. Use `Builder` annotation from `Lombok`.
```java
import lombok.Builder;

@Builder
class User {
    private String firstName;
    private String lastName;
}
```

No more messy constructors and [more](https://projectlombok.org/features/Builder).
```java
User user = User.builder()
                .firstName("Tantia")
                .lastName("Tope")
                .build();
```

## Structural Design Patterns

* A codebase is almost always built of smaller codebases
* Each layer has a common functionality
* How do we create such classes that are reusable and extensible for similar requirements

How do we **structure** a codebase?

### Example

> decorate existing code with extra functionality without modifying that code directly
**[Update]**

```java
DataSource dataSource = new DataSource();
DataSource compressedDataSource = new CompressionDataSource(dataSource);
DataSource encryptedDataSource = new EncryptionDataSource(compressedDataSource);
```
***

# Observer Pattern

## Real world motivation

Imagine you want the new iPhone but they haven't hit the stores yet.
How can you make sure you can buy it as soon as it is available?

### Option 1
You can go to the store daily and check if they have it.

[![](https://mermaid.ink/img/pako:eNqNkTFPxDAMhf-Klbkce4ZDiIKYENJNSF18jUurJnFxU6rqdP8dlxZaiQVPz08vn53kYkp2ZKzp6WOgWFLe4LtgKCJoYZlY4L7rPMETxjNPf_2TSlpsz9xBjo2fQGGyhufaI26Ox91JC8_kPR8gZ5h4gBo_CVJNEGmE5rXmSHcbB32CyFu_sb9hv-hlkoUXBT9wIDhj2ULiwCI8gr3dEOR7gon6_0PfqM_mXUWXFQcjS6uqhw4bB1xVhx08uqVRYTITSIKG9Lkvs10YvWigwliVDqUtTBGvmhs6h4keXaPzja1QV8wMDolPUyyNTTLQT2j9rzV1_QKKuJOe)](https://mermaid-js.github.io/mermaid-live-editor/edit#pako:eNqNkTFPxDAMhf-Klbkce4ZDiIKYENJNSF18jUurJnFxU6rqdP8dlxZaiQVPz08vn53kYkp2ZKzp6WOgWFLe4LtgKCJoYZlY4L7rPMETxjNPf_2TSlpsz9xBjo2fQGGyhufaI26Ox91JC8_kPR8gZ5h4gBo_CVJNEGmE5rXmSHcbB32CyFu_sb9hv-hlkoUXBT9wIDhj2ULiwCI8gr3dEOR7gon6_0PfqM_mXUWXFQcjS6uqhw4bB1xVhx08uqVRYTITSIKG9Lkvs10YvWigwliVDqUtTBGvmhs6h4keXaPzja1QV8wMDolPUyyNTTLQT2j9rzV1_QKKuJOe)

### Option 2
To overcome annoying fanboys, the smart people at the Apple store decide to email all of their customers once the product is available.
[![](https://mermaid.ink/img/pako:eNpNjsFqwzAMhl9F6Ny-QA4dS5tbKWM5jboHYauzaW0XWyGMJO8-hbUwnSTxfb80oc2OscHrPY_WUxE4fpoEWu_nXnS-wHa7g3Y6BAfiGRKPED58TlzB5sgQ0tvyZ7QrOp_yDO3_xRfXGfZT_6AITNaDHaqoWWAM4l-h9RmyV2e92J275C64QQUjBac_TithUIXIBhttHZWbQZMW5YaHI-HOBckFmyvdK2-QBsn9T7LYSBn4BR0CfReKT2r5BWrhVN0)](https://mermaid-js.github.io/mermaid-live-editor/edit#pako:eNpNjsFqwzAMhl9F6Ny-QA4dS5tbKWM5jboHYauzaW0XWyGMJO8-hbUwnSTxfb80oc2OscHrPY_WUxE4fpoEWu_nXnS-wHa7g3Y6BAfiGRKPED58TlzB5sgQ0tvyZ7QrOp_yDO3_xRfXGfZT_6AITNaDHaqoWWAM4l-h9RmyV2e92J275C64QQUjBac_TithUIXIBhttHZWbQZMW5YaHI-HOBckFmyvdK2-QBsn9T7LYSBn4BR0CfReKT2r5BWrhVN0)

### Option 3
You let the Apple Store know that you are interested in buying the new iPhone and they add you to a list.
Once they are available, the Apple Stores lets everyone on the list know.

[![](https://mermaid.ink/img/pako:eNqtks1qwzAQhF9l0aWXNA_gQyClhRZKKeRU8GVjTWJRWXL1E2NC3r3rxKUxDSGH-rQWM6NvFu1V5TVUoSK-MlyFR8PbwE3pSD6ukg-0tKbC5KBtLWgl4-T4wa9Pv0cD3S8W58qCnmGtn9MLBbC1PTlAU6ohQ0fmvfYO8zHg13aKGQILWuWAOb0iUQNiran3mZI_ZlgT0-h-8wkUzLZO5DdThKXWccQTX8PGGrc990qHS-C9YN81pPtBvpGuN2FL2L9BD2CXkf8s69x74iMTiXdi5bXF1RUfq374HKgzsUakmnegNeCIXewQoK-Vvc2uZqpBkCpaHt5-iCuVrKNBqQoZNYfPUpXuILrcak540kbuUcWGbcRMcU5-1btKFSlk_IjGlzuqDt-AiPBX)](https://mermaid-js.github.io/mermaid-live-editor/edit#pako:eNqtks1qwzAQhF9l0aWXNA_gQyClhRZKKeRU8GVjTWJRWXL1E2NC3r3rxKUxDSGH-rQWM6NvFu1V5TVUoSK-MlyFR8PbwE3pSD6ukg-0tKbC5KBtLWgl4-T4wa9Pv0cD3S8W58qCnmGtn9MLBbC1PTlAU6ohQ0fmvfYO8zHg13aKGQILWuWAOb0iUQNiran3mZI_ZlgT0-h-8wkUzLZO5DdThKXWccQTX8PGGrc990qHS-C9YN81pPtBvpGuN2FL2L9BD2CXkf8s69x74iMTiXdi5bXF1RUfq374HKgzsUakmnegNeCIXewQoK-Vvc2uZqpBkCpaHt5-iCuVrKNBqQoZNYfPUpXuILrcak540kbuUcWGbcRMcU5-1btKFSlk_IjGlzuqDt-AiPBX)

### Why is Option 3 the best?
1. You don't have to go to the store daily.
2. You are notified when the iPhones are available.
3. Not everyone is notified when the iPhones are available.

## References
* [Factory Method](https://refactoring.guru/design-patterns/factory-method)
* [Abstract Factory](https://refactoring.guru/design-patterns/abstract-factory)


## Reading List
* [If-else trees](https://blog.mjouan.fr/if-else-trees-vs-solid-principles/)

## Source Code

### Simple Factory

* [Base case](https://github.com/kanmaytacker/design-patterns/blob/june-factory-v0/src/main/java/com/scaler/lld/design/creational/tax/TaxCalculator.java)
* [Refactored with Simple Factory](https://github.com/kanmaytacker/design-patterns/blob/june-factory-v1/src/main/java/com/scaler/lld/design/creational/tax/TaxCalculator.java)

### Abstract Factory and Factory methods
* [Factory Method](https://github.com/kanmaytacker/design-patterns/blob/june-factory-v2/src/main/java/com/scaler/lld/design/creational/theme/Theme.java#L8)
* [Abstract Factory](https://github.com/kanmaytacker/design-patterns/blob/june-factory-v2/src/main/java/com/scaler/lld/design/creational/theme/ThemeComponentFactory.java)

## Assignment

Modify theme package to allow client to dynamically create themes instead of [hardcoding](https://github.com/kanmaytacker/design-patterns/blob/june-factory-v2/src/main/java/com/scaler/lld/design/creational/theme/Client.java#L8) it.

Currently, only primary theme is being used but the client should be able to switch to dark theme based on input. You can assume the input is a constant in the client file.

Effort - `~30 minutes`


