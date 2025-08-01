# hris-vuln-Information-Exposure


#Vulnerability Advisory & Exploit

##Affected Version
  
  HR Integrated System (insert-and-view, ajax01 components)

##Vulnerability Type

  Sensitive Information Disclosure (Hardcoded Database Credentials)

##Advisory (Recommendations)

  Remove hardcoded credentials from source code and use secure environment variables or configuration files outside the web root.

  Enforce strong, unique database passwords and avoid using default accounts such as root.

  Restrict access to database servers via firewall and network segmentation.

  Limit database user privileges according to the principle of least privilege.

##Proof-of-Concept (Exploit)

  Example vulnerable code in insert-and-view/db.php and ajax01/api.php:

    $conn = mysql_connect('localhost','root','') or die(mysql_error());

##Exploit Steps:

1.Download or access the PHP source files of the application.

2.Locate the database connection code with hardcoded credentials.

3.Use the exposed credentials to connect to the database server:

    mysql -u root -p

4.When prompted for a password, leave it blank to gain unauthorized access.

5.Retrieve, modify, or delete sensitive information from the database.
