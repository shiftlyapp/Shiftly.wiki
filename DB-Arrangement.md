## Database Platform

<img src="https://github.com/Technion236503/2019a-Shiftly/blob/master/wiki_pics/firebase.png" width="20%" align="right">
The application relies on Firebase Realtime database by Google (<a href="http://firebase.google.com">Link</a>).
The Firebase Realtime Database is a cloud-hosted database. Data is stored as JSON and synchronized in realtime to every connected client. 
The Realtime Database is a NoSQL database and as such has different optimizations and functionality compared to a relational database. The Realtime Database API is designed to only allow operations that can be executed quickly.

## Database Structure

The database's structure looks as follows:
<br>
<img src="https://github.com/Technion236503/2019a-Shiftly/blob/master/wiki_pics/db1.png" width="45%">

There are two relevant main entries: `Users` and `Groups`.
* `Users`: Contains the different users of the application. Each `User` is identified by his own **unique** ID (UID).
Every `User` has 4 entries which stores his personal details, such as `firstname`, `lastname`, `email` and `groups_count` (number of groups he belongs to). Additionally, a child entry named `groups` which contains the groups that the `User` is a member of (represented by their UID).
<br>
<img src="https://github.com/Technion236503/2019a-Shiftly/blob/master/wiki_pics/db3.png" width="50%">

<br><br>
* `Groups`: Contains the different groups of the application. Each `Group` is identified by its own **unique** ID (UID), similarly to `Users`. Every `Group` entry has a field named `admin`, which contains the `User` UID who opened the `Group`. In addition, there is an entry for the `members_count` (number of Users in the Group), the `group_name` and the timeslots, which contains its `timeslots` used for the [Algorithm](https://github.com/Technion236503/2019a-Shiftly/wiki/Algorithms-Used).
<br>
<img src="https://github.com/Technion236503/2019a-Shiftly/blob/master/wiki_pics/db2.png" width="50%">

