<!-- # Template
### Class 1
| Responsibilities | Collaborators |
| --- | --- |
| text | text |

# Code
### ScannableCode
| Responsibilities | Collaborators |
| --- | --- |
| Contains raw data | Photo |
| | CodeScanner |

### QR-Code
| Responsibilities | Collaborators |

### HashedCode
| Responsibilities | Collaborators |
| --- | --- |
| Contains hashed data from scannable code | CodeConverter |
| Calculates score based on the given system | |

### CodeScanner
| Responsibilities | Collaborators |
| --- | --- |
| Retrieves ScannableCode from Photos | Photo |
| | ScannableCode |

### CodeConverter
| Responsibilities | Collaborators |
| --- | --- |
| Converts ScannableCode to HashedCode | ScannableCode |
| | HashedCode |

# Photo
### Photo
| Responsibilities | Collaborators |
| --- | --- |
| Contains scannable code | Player |
| Contains geolocation of the scannable code | CodeScanner |
| | ScannableCode |
| | Map |


# Player
### Player
| Responsibilities | Collaborators |
| --- | --- |
| Takes photos such that code is scannable and geolocation is saved ## | ScannableCode |
| | Map |
| | Photo |
### PlayerDB
| Responsibilities | Collaborators |
| --- | --- |
| Store Player's information | --- |


# Map
### Map
| Responsibilities | Collaborators |
| --- | --- |
| Places all photos on the map using their geolocation | Photo | -->








### A high-level overview of the main classes and their responsibilities in the QR code hunting app using CRC cards.

# LandingPageActivity
| Responsibilities | Collaborators |
| --- | --- |
| Allows user/player to sign up to create a new account | LeaderboardActivity |
| Connects with the FireBase FireStore to store the data| QRCodeActivity|
| Views the first page of the app to the user| SignUpActivity |
| |Hash|
| |FireStore|

# LeaderboardActivity
| Responsibilities | Collaborators |
| --- | --- |
| Displays the leaderboard with scores | UserProfileActivity |
| Connects with the FireBase FireStore to store the data| QRCodeActivity|
| Displays the user's friends' scores| SignUpActivity |
| |Hash|
| |FireStore|
| |Player|

# QRCodeActivity
| Responsibilities | Collaborators |
| --- | --- |
|Scans and recognises QR codes and barcodes|LandingPageActivity|
|Hashes the scanned code and score it based on a scoring system|LeaderboardActivity|
|Takes a photo of the scanned object|Map|
|Records geolocation of the scanned code|UserHomeActivity|
|Adds the score and the hash of the scanned code to the player's account|UserProfileActivity|
||ScanActivity|
||Player|
||QR_Code|

# QR_Code
| Responsibilities | Collaborators |
| --- | --- |
| Contains a Hash object, photo with geolocation, and name of the QRCode | Hash |
| Allows the player to scan the QR_Code | FireStore |
| Stores the photo with geolocation | QRCodeActivity |
| Gets photo of the QR_Code and geolocation| UserHomeActivity |
| | LeaderboardAcitvity |

# Hash
| Responsibilities | Collaborators |
| --- | --- |
| Contains hashed string | QRCode |
| Calculates score from hashed string based on some rule| |

# Photo
| Responsibilies | Collaborators |
| --- | --- |
| Stores geolocation of the QR Code internally | QRCode |
| Shows the whereabouts of the QR Code | Scanner |

# Player
### PlayerAccount
| Responsibilities | Collaborators |
| --- | --- |
|Store player's information, including the total score, scanned QR codes, and photos|QRCodeScanner|
|Player enters their personal information (username, email, phoneNumber)|Map|
|Player can also remove the QR codes if they wish|FireStore|
|Store the hash of the scanned QR codes to avoid duplicates|
|Provide a summary of the player's activity, including the highest-scoring QR codes, the number of QR codes, and the total score||

### FireStore
| Responsibilities | Collaborators |
| --- | --- |
|Store player's information, including the total score, scanned QR codes, and photos|QRCodeActivity|
|Adds the new personal file(s) and QR codes to the database when being added|Map|
|Removes the QR codes from the database when being removed by the user|Player|
|Store the hash of the scanned QR codes to avoid duplicates|LandingPageActivity|
|Provide a summary of the player's activity, including the highest-scoring QR codes, the number of QR codes, and the total score|LeaderboardActivity|
||UserHomeActivity|
||UserProfileActivity|
||Hash|




# Scoring

### ScoringSystem
| Responsibilities | Collaborators |
| --- | --- |
|Score the QR codes based on certain properties like hex digits|QRCodeScanner|
|Provide a score for each scanned QR code|PlayerAccount|
|Store a record of the scores of all scanned QR codes||

### ScoreDB
| Responsibilities | Collaborators |
| --- | --- |
|Maintains the score of a particular player in DB|ScoringSystem|
||ScoreDBConnector|


# Map 
| Responsibilities | Collaborators |
| --- | --- |
|Show the location of the scanned QR codes on a map|PlayerAccount|
|Show other players' activity, including their scanned QR codes and photos| Photo |
|Allow players to search for QR codes in a certain region||



