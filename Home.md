**Way :** System will read record one by one from source database and insert/convert record one by one to the destination database/databases in real time.The progress and state of ongoing process will be reflected in dashboard in real time.

Template(it is the rule for conversion) holds the information about the relation among or between multiple databases .

**Technology to use:-**

**Server Side:** Node.js,socket.io: (express.js or sails.js)

**Client/Browser Side:** Angular.js,D3.js:

**System Wide Global Variables**

1. CDB: - Control Database
2. SDB: - Source database
3. DDB: - Destination database.
Destination Database may be multiple like
Database1,Database2......Database n