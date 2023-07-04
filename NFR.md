# NFRs (non-functional requirements) and quality attributes

**Non-functional requirements or NFRs** are a set of specifications that describe the system’s operation capabilities and constraints and attempt to improve its functionality. These are basically the requirements that outline how well it will operate including things like speed, security, reliability, data integrity, etc.

<img src="https://user-images.githubusercontent.com/18613713/250960065-756bdb1f-5a35-48af-8600-b25219f873a0.svg" alt="Nonfunctional_Requirements_F03" width="600">

## Non-Functional requirement types and what to consider:

1. **Performance**. Focuses on the system's speed, efficiency, and workload. I.e., how fast does the system respond?
2. **Scalability**. Ensures the system can respond to changes in demand. I.e., how will the system pull on additional resources?
3. **Reliability**. Defines the system’s availability and the tolerance for failure I.e., what’s the target uptime?
4. **Resilience**. Defines how quickly a system can recover if it fails. I.e., how does the reset process work?
5. **Security**. Focuses on how the system is kept secure, stores data, and responds to attacks. I.e., what are the security protocols of the site?
6. **Usability**. Specifies how systems should operate for the customer/end-user. I.e., how many clicks to get to a certain place?
7. **Maintainability**. Ensures the system is easy to upgrade and troubleshoot. I.e., what format is the error log?
8. **Modifiability**. Defines how the system can be changed if required. I.e., how can users customize certain features? How can developers adjust the code?
9. **Localization**. Specifies how a system will adapt to the user’s location. I.e., how will the system detect and display different languages/currencies?
10. **Regulatory**. Ensures the system is legally compliant. I.e., how does this system comply with ISO27001?

## Functional vs Non Functional Requirements

Parameters | Functional Requirement | Non-Functional Requirement
-- | -- | --
What is it? | Verb | Attributes
Requirement | It is mandatory | It is non-mandatory
Capturing type | It is captured in use case. | It is captured as a quality attribute.
End-result | Product feature | Product properties
Capturing | Easy to capture | Hard to capture
Objective | Helps you verify the functionality of the software. | Helps you to verify the performance of the software.
Area of focus | Focus on user requirement | Concentrates on the user’s expectation.
Documentation | Describe what the product does | Describes how the product works
Type of Testing | Functional Testing like System, Integration, End to End, API testing, etc. | Non-Functional Testing like Performance, Stress, Usability, Security testing, etc.
Test Execution | Test Execution is done before non-functional testing. | After the functional testing
Product Info | Product Features | Product Properties

## Advantages of Non-Functional Requirement

- The nonfunctional requirements ensure the software system follow legal and compliance rules.
- They ensure the reliability, availability, and performance of the software system
- They ensure good user experience and ease of operating the software.
- They help in formulating security policy of the software system.

## Disadvantages of Non-functional requirement

- None functional requirement may affect the various high-level software subsystem
- They require special consideration during the software architecture/high-level design phase which increases costs.
- Their implementation does not usually map to the specific software sub-system,
- It is tough to modify non-functional once you pass the architecture phase.

## _Links_
- [Non-functional requirements](https://www.altexsoft.com/blog/non-functional-requirements/)
- [non-functional requirement example](https://www.guru99.com/non-functional-requirement-type-example.html)
