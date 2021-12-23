Reflection can be a very handy tool in development, escpecially in game development. Unfortunately C++ language doesn't provide any reasonable level of reflection and it will not provide it in the foreseeable future. Moreover, it lacks vital tools for a convenient proprietary implementation. For a very long time this library was at my domestic disposal waiting for being deprecated and abandoned with C++ evolution. But it is neither deprecated nor has a replacement been found because there is no library that can meet all my design goals.

# Design goals
This library was designed with these goals in mind:
- header only and lightweight
- no external preprocessing
- no manual class\properties registration
- everything that can be done automaticaly must be done that way
- reflection shall not interrupt native C++ language features if possible:
    - multiple and virtual inheritance support
    - in-class member initialization
- no type limits, all C++ types and containers can be used as properties
- an option to have custom property getter and setter
- an option to implement a serializer\deserializer for templated classes (like stl containers) in a general way with the type as a template parameter (explained later)


