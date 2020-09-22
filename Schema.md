* Users
** Username
* 			○ Email
* 			○ Country
* 			○ Description
* 			○ Photo (file)
* 			○ Password_digest
* 			○ Session_token
* 			○ (indexes on username, email)
		- Release
			○ Artist ID
			○ Type (album/ep/single/compilation)
			○ Year
			○ Label
			○ Title
			○ Price
			○ Photo (file)
			○ (indexes on artistId and title)
		- Track
			○ Release ID
			○ Title
			○ Track number
			○ Duration (maybe auto-loaded from file?)
			○ Audio (file)
		- Genre
			○ Title
		- Taggings
			○ Release ID
			○ Genre ID
		- ActiveStorageAttachments  (default columns)
ActiveStorageBlobs (default columns)