As the code is being converted from VB.net to C#, we will be using a C# coding standard, as elements of the standard may be lost in the conversion, hence standards will be implemented post transition. 

As Microsoft created C# themselves, it would be fitting that the most proper standard to use would be the Microsoft standard for C#. The convention has four main parts to it:  Naming, Layout, Commenting, and Language, that aim to make the code look consistent for ease of reading and assessment, as well as to improve how easy it is to maintain and duplicate. 

The **naming** conventions cover what and how variables can be named in their respective context. The a few of the conventions are as follows…
-	In short examples that do not include using directives, use namespace qualifications. 
-	Qualified names can be broken after a dot (.)
(i.e. “var currentPerformanceCounterCategory = new System.Diagnostics.
PerformanceCounterCategory();” )

The **layout** conventions focus on improving code readability so a reader doesn’t have to focus on trying to read the code, they just have to understand the content of the code. The some of the  conventions are as follows…
-	Write only one statement per line.
-	Write only one declaration per line.
-	Use parentheses to make clauses in an expression apparent (i.e. “((val1 > val2) && (val1 > val3))” )

The **commenting** conventions state when and how to implement comments in the code, they are as follows… 
-	Place the comment on a separate line, not at the end of a line of code.
-	Insert one space between the comment delimiter (//) and the comment text 
(i.e. “// comment”)
-	Do not create formatted blocks of asterisks around comments.

The **language** conventions covers what practices the team should follow when doing particular coding techniques and elements. These covered techniques and elements are…
-	String Data Type
-	Implicitly Typed Local Variables
-	Unsigned Data Type
-	Arrays
-	Delegates
-	try-catch and using Statements in Exception Handling
-	&& and || Operators
-	New Operator
-	Event Handling
-	Static Members
-	LINQ Queries

The full set of conventions can be found here: https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/inside-a-program/coding-conventions
