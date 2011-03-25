**1- 

**2- QcTool

**3- last Scripts

File : tarchiveLoader :

How to make it work

Must change ( 2 places ) Mincinfo --> mincinfo

line 729 : concat_mri.pl --> ./concat_mri.pl

In your profile template :

   $subjectID{'PSCID'} =~ s/((\d){3})$//; --> $subjectID{'PSCID'} =~ s/((\d){8})$//;