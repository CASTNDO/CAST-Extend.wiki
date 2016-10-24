# Description

# In what situation should you install this extension?

# _Your Extension_ Support versions
if you technology has released several versions it is important to describe which versions are supported

# Function Point, Quality and Sizing support

This extension provides the following support:

   *  Function Points (transactions): a green tick indicates that OMG Function Point counting and Transaction Risk Index are supported
*     Quality and Sizing: a green tick indicates that CAST can measure size and that a minimum set of Quality Rules exist


# CAST AIP compatibility

This extension is compatible with:

# Supported DBMS servers

This extension is compatible with the following DBMS servers:
(coche)	(coche)	(erreur)


# Prerequisites
(coche)	An installation of any compatible release of CAST AIP (see table above)


# Bug Fix List

Please see Entity Framework 1.0 - Bug Fix List.

# Download and installation instructions

Please see:  Extension download and installation.


# Packaging, delivering and analyzing your source code

Once the extension is installed, no further configuration changes are required before you can package your source code and run an analysis. The process of packaging, delivering and analyzing your source code does not change in any way:

    Package and deliver your application (that includes source code which uses the Entity Framework) in the exact same way as you always have. You can refer to the existing official CAST documentation for more information about this - see: http://doc.castsoftware.com/display/DOC80/Source+Code+Delivery+Guide+for+Application+Teams.
    Analyze your delivered J2EE application source code in the CAST Management Studio in the exact same way as you always have - the source code which uses Silverlight will be detected and handled correctly. You can refer to the existing official CAST documentation for more information about configuring an analysis - see: http://doc.castsoftware.com/display/DOC80/2.+Application+Analysis+Process+with+CAST+AIP

# What results can you expect?

## Objects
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

## Links
Public C#/VB.NET class	Rely on	Entity object	
Entity object	Use	Database table 	
Class property get/set	Call	Conceptual property
	
Conceptual property	Call	Storage Model Property	
Storage Model Property	Use	Database table	


# Limitations

In this section we list the most significant functional limitations that may affect the analysis of applications using Entity Framework:

* Limitation 1
* Limitation 2


