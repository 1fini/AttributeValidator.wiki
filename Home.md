# Attribute Validator Project Wiki

## The project :
The code of this project is aimed to be released in a NuGet package that is available on the [nuget.org](https://www.nuget.org) website. 

## Roadmap:
There will be a code sample here to show how to use the NuGet to get automatic attribute validation. 
1. Extension to get automatic attribute validation on other methods than those marked with the tag [OperationContract]
2. Support of custom validation for each attribute. For example, if you want to overload the email validation method you will be able. If you want to add another control on this attribute and keep the default one, it will be possible too.

## Sample Code
You can find a Program.cs file in the AttributeValidator folder of the repository. You will see how it works and how to use the NuGet fonctionnalities. 
At the moment, only the methods marked [OperationContract] are checked for attribute validation.



