# `PackageBase`
| name        | data-type           | details  |
| ------------- |:-------------:| -----:|
|`id`            | integer       | PK, unique |
|`name`       | text    |   not null, unique |
|`heightOptions`       | array(integer)    |   not null |
|`widthOptions`| array(integer)       |    not null |
|`depthOptions`| array(integer)      |    not null |
|`materialOptions`| array(text)    |    not null |
|`unitPrice`| integer    |    not null |


`hasMany : SavedPackageDesigns`


# `User`
| name        | data-type           | details  |
| ------------- |:-------------:| -----:|
| `id`            | integer       | PK, unique |
|   `email`       | string      |   not null, unique |
|`hashedPassword`| string       |    not null |
|`createdAt`           | timestamp       |    not null |
|`updatedAt`           | timestamp       |    not null |

`hasMany : SavedPackageDesigns` **bonus** :`hasMany : Orders`, 


# `SavedPackageDesign`
| name        | data-type           | details  |
| ------------- |:-------------:| -----:|
| `id`            | integer       | PK, unique |
|`name`    | text       |    allow null |
|`userId`    | integer       |    FK, not null |
|`packageBaseId`    | integer       |    FK, not null |
|`createdAt`           | timestamp       |    not null |
|`updatedAt`           | timestamp       |    not null |

`hasMany: PackageFaces`
`belongsTo: User`
`belongsTo: PackageBase`


# `PackageFace`
| name        | data-type           | details  |
| ------------- |:-------------:| -----:|
| `id`            | integer       | PK, not null, unique |
|`side`    | text       |    not null |
|`color`    | text       |    allow null |
|`packageDesignId`    | float       |    FK, not null |

`belongsTo : SavedPackageDesign`
`hasOne : TextStyle`
`hasOne : ImageStyle`


# `ImageStyle`
| name        | data-type           | details  |
| ------------- |:-------------:| -----:|
| `id`            | integer       | PK, not null, unique |
|`url`    | text       |    not null |
|`cover` (size)   | text       |    not null |
|`packageFaceId`  | integer       |    FK, not null |

`belongsTo : PackageFace`

# `TextStyle`
| name        | data-type           | details  |
| ------------- |:-------------:| -----:|
| `id`            | integer       | PK, not null, unique |
|`text`    | text       |    not null |
|`fontSize`   | integer       |    not null |
|`fontFamily`   | text       |    not null |
|`color`   | text       |    not null |
|`packageFaceId`  | integer       |    FK, not null |

`belongsTo : PackageFace`