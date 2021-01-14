# IOSP - Integration Operation Segregation Principle

![IOSP](https://raw.githubusercontent.com/MaddinJay/Extreme-Programming/main/images/IOSP.png)

Differentiation between
- Operations
- Integrations 

**Integrations** serve for...
- organisation of program structure
- include no logic
- to be tested by regression tests (process logic) 
- "caller" 

**Operations** serve for...
- smallest unit, that include only logic
- no calls of operations
- independent from program logic -> easy to test
- connected by integrations
- testable 

=> **Leads to Clean Code** by **OOFP** (Object Orientation and Functional Programming) and **Symmetrie**



