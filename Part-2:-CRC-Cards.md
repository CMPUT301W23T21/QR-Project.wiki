# Template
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
| Places all photos on the map using their geolocation | Photo |