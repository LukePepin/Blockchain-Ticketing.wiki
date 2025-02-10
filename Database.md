# Choosing The Database For a Student Blockchain Ticketing System
## SQL vs NoSQL
What is SQL and NoSQL?
- SQL is a relational database, meaning we have multiple tables, and within each table is a subset of data we want to account for (e.g., Users, Tickets, Events). The table is broken into rows and collumns which signify the record and attributes of the record. We can relate different tables inside the entire databases with primary keys and foreign keys.
  - If we have a 10 records inside a user database table with 5 attributes: name, age, email, netid, and tickets. We can then classify the user with those attributes. The netid in this case would be the unique key since it is unique for that individual, no others can carry that same weight. The foreign key in this instance will connect to another table inside that databse, making it relating to another table, hence the name relational database. The tickets in this can be the foreign key pointing us to a ticket table and so forth.
- NoSQL is a non-relational database, meaning we are able to store both structured data, like JSON or key to value pairs. We are able to store for example graphs, or we can even store files. There is no fixed schema which can be useful and can be horizontally scaled meaning we do not need to upgrade the original server, making it easier to handle large-scale applications and growing data volumes.

Both types of databases need to be accessed with some sort of data base handler. Connecting the backend to the frontend to the user. For example in mySQL, a SQL type database, it conducts databases as so, written in PHP:
``` 
$dsn = "mysql:host=localhost;dbname=local_database";
$dbusername = "root";
$dbpassword = "";
try{
   //php data objects, line is important since its the connection
   $pdo = new PDO($dsn, $dbusername, $dbpassword);
   $pdo->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
} catch (PDOException $e) {
   echo "Connection failed: ". $e->getMessage();
};
```

This implemention is just the connection from the database to the scripts, and in this case the username is the root server, our computer and the password to access everything, since its locally is just nothing. Not the most secure but this is a type of implementation.

To access this database and alter its content for any process for the user, we can run. This example is based on google accounts written in PHP:
```
function updateUser($pdo, $sub, $name, $givenName, $familyName, $email,$picture){

   //dont want to create another account for the same user so we check if the sub(google id) exists in the database
   $query = "SELECT COUNT(*) FROM users WHERE google_id = :google_id";
   $statement = $pdo->prepare($query);
   $statement->bindParam(":google_id", $sub);
   $statement->execute();
   $userExists = $statement->fetchColumn();

   if ($userExists) {
      return;
   } else {

      //we can be sure they haven't logged in with us before, therefore prepare the statement to be inserted into the database safely
      $query = "INSERT INTO users (google_id, name, given_name, family_name, email, picture)
                VALUES (:google_id, :sub, :given_name, :family_name, :email, :picture);";

      $statement = $pdo->prepare($query);
      $statement -> bindParam(":google_id", $sub);
      $statement -> bindParam(":sub", $name);
      $statement -> bindParam(":given_name", $givenName);
      $statement -> bindParam(":family_name", $familyName);
      $statement -> bindParam(":email", $email);
      $statement -> bindParam(":picture", $picture);

      $statement -> execute();
      $pdo = null;
      $statement = null;
   }
}
```
And finally to access this function you would have to have it in scope of the script which can then populate the database like so. This function comes after receiving the payload of the google API for login, also written in PHP:
```
updateUser($pdo, $payload['sub'], $payload['name'], $payload['given_name'], $payload['family_name'], $payload['email'], $payload['picture']);
```

# What We Chose
In my opinion we should choose a SQL database since tickets to users to games are all relating in one way or another and ticket generation is just a list of char's and int's. We can use a different service to display the ticket to user if we for example wanted QR codes that the user would scan. The actual hashvalue of the ticket can be converted to QR codes.