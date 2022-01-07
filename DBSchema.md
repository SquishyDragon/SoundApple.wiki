Users
| Name   |      Data Type   |
|----------|:-------------:|
| id |  int | 
| userName | varchar  |
| email | varchar |
| hashedPassword | string |

One User can have many albums with ref: id

One User can have many tracks with ref: id



Albums
| Name   |      Data Type   |
|----------|:-------------:|
| id |  int | 
| userId | int  |
| title | varchar |
| img | url |

Many albums can have one user with ref: userId

One Album can have many Tracks with ref: id



Tracks
| Name   |      Data Type   |
|----------|:-------------:|
| id |  int | 
| userId | int  |
| albumId | int |
| title | varchar |
| audio | url |

Many tracks can have one Album with ref: albumId

Many tracks can have one User with ref: userId

