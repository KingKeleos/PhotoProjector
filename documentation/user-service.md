# User Service

This microservice will allow the api to create users inside the PostgreSQL Databse.
It will allow the CRUD functionality necessary for general users of the website.

Users on the website will need roles for accessing certain parts of the website.
For example it will need at least one Administrator, which has priviledged access and
can update data within the website alone.

Users also should be able to be added as participants to projects.
These participants should then be added to roles.

1. Model/Cosplayer
2. Photographer/Videographer
3. Assistant

Additionally I would like users to also have profile pictures that will be used within the website for better visibility.

Every user should have the ability to add watermarks on their media. In that way, stealing, or accidentally copying images not meant for release can be prevented.