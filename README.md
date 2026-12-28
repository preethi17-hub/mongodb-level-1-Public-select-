MongoDB Level 1 – Installation and Database Operations

1. Overview

This project demonstrates basic MongoDB database operations using MongoDB Atlas (M0 Free Cluster).

2. Setup Details

- Platform: MongoDB Atlas
- Cluster: Cluster0
- Plan: M0 Free
- Database: StudentDB
- Collection: Students

3. Steps Performed

1. Created a MongoDB Atlas account.
2. Created an M0 Free cluster.
3. Created a database named StudentDB.
4. Created a collection named Students.
5. Inserted 5 student documents.
6. Executed a filter query to find students studying BSc CT.

4. Filter Query

{ "course": "BSc CT" }

5. Expected Result

The query returned students named Arun and Priya.

6. Problems Faced and Solutions

- Problem: MongoDB Shell installation was not available directly on Android.
- Solution: Used MongoDB Atlas Data Explorer to perform database operations through a browser.

7. Screenshots

Screenshots of the cluster, database, inserted documents and filter results will be added here.

8. Conclusion

Successfully created a MongoDB Atlas database, inserted five documents and executed a filter query.

Problem: MongoDB Shell (mongosh) does not officially support direct installation on Android.

Solution: Used MongoDB Atlas Data Explorer through a mobile browser to create the database, insert 5 documents, and execute a filter query.
