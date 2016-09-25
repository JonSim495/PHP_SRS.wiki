# Background
As our group members having problem on accessing to our database. In this wiki page, I am going briefly to explain on how to access to the database we are having.  

# Database Information
We are using MySQL as database, version are as follow:  

    $ mysql --version
    mysql Ver 14.14 Distrib 5.7.15, for Linux (x86_64) using EditLine wrapper

The database is located at [tzhongyan.com](http://tzhongyan.com/). As the remote access is disabled, there are two ways of accessing our database.  

# Accessing it via phpMyAdmin  
This is the easiest way of manipulating database data, but please **do not** mess up with other database within the database. phpMyAdmin can be accessed on http://swe30010.tzhongyan.com/phpmyadmin. This is particularly useful for adding tables before we start adding in data into the database.

# Accessing it using PHP  
Since this is the ultimate goal we are going to do, making the sales reporting system works mainly relies on calling SQL calls using PHP. However, there are several things we need to consider on using this method:

1. We need to get the PHP call and authentication correct.
2. The PHP file **MUST BE** on the server.

## PHP call and authentication
In this project, I am using procedural MySQL to connect to the database, you guys can use objected-oriented approach, I think that shall work fine.  
The code shall look something like this:

	<?php
		  $servername = "localhost";
		  $username = "";  // fill in authentication data, starred on slack
		  $password = "";
	
		  // Create connection
		  $conn = mysqli_connect($servername, $username, $password);
		  // Check connection
		  if (!$conn) {
			  die("Connection failed: " . $conn->connect_error);
		  }
		  // Attempt query, MySQL calls within $sql. 
		  //You can test in phpMyAdmin to see if there's any syntax error or functionality beforehand.
		  $sql = "SELECT * FROM `swe30010`.`Inventory`";
		  $result = mysqli_query($conn, $sql);

		  /* Manipulate with $result, should have rows */
		  
		  //remember to close connection
		  mysqli_close($conn);
	?>

Remember to enter the authentication before uploading to the server for testing and showing, and remove the authentication before pushing onto this git.

For more information on this, click [here](http://www.w3schools.com/php/php_mysql_connect.asp).

## Putting PHP file onto server
Our server is located at tzhongyan.com, and the port opened for sftp is 8443. The easiest way is to download [WinSCP](https://winscp.net/eng/download.php) and put your files within public_html.  
The authentication is, once again, being starred in slack board.  

Or alternatively, we can use command line SFTP to achieve the same effect:

    sftp -P 8443 user@tzhongyan.com

Type in the password and `cd` into the proper folder, you can use `put` command to upload file from your local machine.  

This enables us to test our PHP file that is located at https://swe30010.tzhongyan.com/