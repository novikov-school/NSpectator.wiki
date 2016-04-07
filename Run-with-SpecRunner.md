You can use SpecRunner in Package Manager Console to run specs from your assemblies

```powershell

PM> SpecRunner myspecs/bin/Debug/myspecs.dll Cool_spec

```

You will see the output of the spec Cool_spec execution. Removing the second (spec class) parameter will produce running all the specs in defined assembly.
