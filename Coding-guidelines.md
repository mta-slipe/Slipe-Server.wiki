These are a coding guidelines for the project, when in doubt, consult [the Microsoft naming guidelines](https://docs.microsoft.com/en-us/dotnet/standard/design-guidelines/naming-guidelines) for anything not included in this list:

Casing:  
- Use PascalCasing for classes, structs, methods, properties, events and enums
- Use camelCasing for fields, parameters and local variables

Naming:  
- Use full worlds instead of abbreviations
- Use method names that describe what the method does
- Do not use Hungarian notation
- Do not use underscores in variable names
- Minimize amount of comments, often comments can be replaced by proper method / variable names

CLR type names vs aliases
- When referencing a type in a method name, use the CLR type name over aliases
- When using a CLR type as a variable type use the alias instead of the CLR type

Namespaces:
- Use namespaces that correspond to directories
- Use PascalCase for namespaces

 