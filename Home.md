Everything in this video applies except obfuscation, which has been removed.

<a href="http://www.youtube.com/watch?feature=player_embedded&v=r3eGK-dSYuw" target="_blank"><img src="http://img.youtube.com/vi/r3eGK-dSYuw/0.jpg" 
alt="BISM Normalizer Internals" border="10" /></a>

### COMMAND TO PERFORM A RELEASE BUILD

Output goes to bin\ReleaseObfusc

`msbuild BismNormalizer.csproj /verbosity:m /target:Rebuild /property:Configuration=Release`

### TO SET UP NEW DEVELOPMENT MACHINE 

Requires VS SDK (comes with VS installer from VS 2015). If necessary, see installing SDK from Solution section [Install VS SDK](https://msdn.microsoft.com/en-us/library/mt683786.aspx).

In project properities > Debug tab, set
* Start External Program: C:\Program Files (x86)\Microsoft Visual Studio 14.0\Common7\IDE\devenv.exe
* Command Line Arguments: /rootsuffix Exp

May need to temporarily comment out following from BismNormalizer.csproj to load project into VS for 1st time. After 1st successful load, add back.

`Import Project="..\packages\MSBuild.Extension.Pack.1.8.0\build\net40\MSBuild.Extension.Pack.targets"`

Do a Release build from the command-line to set up cross project references (see above).

To install Microsoft.Office.Interop.Excel, run the following command in the Package Manager Console

`Install-Package Microsoft.Office.Interop.Excel`

To install Json.NET, run the following command in the Package Manager Console

`Install-Package Newtonsoft.Json`

To install MSBuild.Extension.Pack, run the following command in the Package Manager Console

`Install-Package MSBuild.Extension.Pack`

### TEST CASES

* Relationship with same internal name - by changing table names that were originially in both source and target
* Different possible routes to an active dimension (via source gives you a different active relationship than via original target) - the one from the target wins.
* Same table name different connection
* Rename objects resulting in same name/different ids and vice versa
    - Change table name in target
    - Change table name in source
    - Test a table with a combination of relationships
        - some that will be valid after update child table, some won't
        - some that will be valid after update parent table, some won't
* Connection different ID
* Create measure that already exists in target, but in a different table
* Create KPI that already exists in target, but in a different table
* Blank db with no cube and/or mdx script
* Relationship to non unique key column
* Create a relationship between 2 tables where the parent attribute name is the same, but the id is different
* Reopen the BIM file in middle of comparison - does it invalidate comparison?
* Checking out bim file that's under source control as part of BISM Norm update to a project
* Pasted tables

