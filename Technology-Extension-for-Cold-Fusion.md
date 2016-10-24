Description

This extension provides support for Entity Framework. The calculation of Automatic Function Points for your .NET analyses will be supplemented through the creation of new objects and links specific to Entity Framework framework that will link back to objects/links produced by the base .NET analyzer.
In what situation should you install this extension?

If your .NET application contains Entity Framework source code and you want to view these object types and their links, then you should install this extension. More specifically the extension will identify:

    "use" links from Entity Framework objects to participating Database tables
    "rely on" links from C#/VB.NET Classes to Entity Wrapper objects

Entity Framework support

Entity Framework is delivered with the .NET Framework. Therefore the following .NET frameworks are supported by this extension:
3.0 and above	(coche)
Function Point, Quality and Sizing support

This extension provides the following support:

    Function Points (transactions): a green tick indicates that OMG Function Point counting and Transaction Risk Index are supported
    Quality and Sizing: a green tick indicates that CAST can measure size and that a minimum set of Quality Rules exist

(coche)	(erreur)
CAST AIP compatibility

This extension is compatible with:
8.1.x	(coche)	C# and VB.NET
8.0.x	(coche)	C# and VB.NET
7.3.7 and all subsequent 7.3.x releases	(coche)	C# only
Supported DBMS servers

This extension is compatible with the following DBMS servers:
(coche)	(coche)	(erreur)
Prerequisites
(coche)	An installation of any compatible release of CAST AIP (see table above)
Bug Fix List

Please see Entity Framework 1.0 - Bug Fix List.
Download and installation instructions

Please see:  Extension download and installation.
Packaging, delivering and analyzing your source code

Once the extension is installed, no further configuration changes are required before you can package your source code and run an analysis. The process of packaging, delivering and analyzing your source code does not change in any way:

    Package and deliver your application (that includes source code which uses the Entity Framework) in the exact same way as you always have. You can refer to the existing official CAST documentation for more information about this - see: http://doc.castsoftware.com/display/DOC80/Source+Code+Delivery+Guide+for+Application+Teams.
    Analyze your delivered J2EE application source code in the CAST Management Studio in the exact same way as you always have - the source code which uses Silverlight will be detected and handled correctly. You can refer to the existing official CAST documentation for more information about configuring an analysis - see: http://doc.castsoftware.com/display/DOC80/2.+Application+Analysis+Process+with+CAST+AIP

What results can you expect?

Once the analysis/snapshot generation has completed, you can view the results in the normal manner. The following objects and links will be displayed in CAST Enlighten:
Objects
	Entity Wrapper
	Conceptual Model
	Conceptual Class
	Conceptual Property
	Database Object
	Mapping Model
	Mapping Class
	Mapping Property
	Storage Model
	Storage Model Table
	Storage Model Property
Links
Public C#/VB.NET class	Rely on	Entity object	
Entity object	Use	Database table 	
Class property get/set	Call	Conceptual property
	
Conceptual property	Call	Storage Model Property	
Storage Model Property	Use	Database table	
Limitations

In this section we list the most significant functional limitations that may affect the analysis of applications using Entity Framework:

    Analyzing the participating database tables is mandatory for the extension to work correctly.
    No support for links between LINQ and SQL objects
    Entity Framework objects are not correctly presented in the CAST Engineering Dashboard.
    Enum Collections are not supported.
    DBContexts are not supported.