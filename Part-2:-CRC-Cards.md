# Template
### Class 1
| Responsibilities | Collaborators |
| --- | --- |
| text | text |

# ScannableCode
### ScannableCode
| Responsibilities | Collaborators |
| --- | --- |
| Contains data in the right format | Photo |
| Calculates score based on the scoring system | Scanner |

# Photo
### Photo
| Responsibilities | Collaborators |
| --- | --- |
| Contains a scannable code | Player |
| Contains geolocation of the scannable code | Scanner |
| | ScannableCode |
| | Map |


# Scanner
### Scanner
| Responsibilities | Collaborators |
| --- | --- |
| Retrieves a scannable code from a photo | ScannableCode |
| | Photo |


# Player
### Player
| Responsibilities | Collaborators |
| --- | --- |
| Takes photos such that code is scannable and geolocation is saved | ScannableCode |
| | Map |
| | Photo |


# Map
### Map
| Responsibilities | Collaborators |
| --- | --- |
| Places all photos on the map using their geolocation | Photo |