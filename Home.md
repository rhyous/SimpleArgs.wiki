This wiki will hold examples:

### File Parameter Example ###

This parameter accepts a file. It uses SourceFile="filename.txt" or f="Filename.txt".
It is required.
It has a CustomValidation to make sure the file exists.
It must be the first arg. (This might not be enforced in code yet and might still be a todo item)

```
new Argument
{
    Name = "SourceFile",
    ShortName = "f",
    Description = "The file to search in. Must be first.",
    Example = @"myfile.txt",
    SequenceId = 0,
    IsRequired = true,
    CustomValidation = (value) => File.Exists(value)
}
```
