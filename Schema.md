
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
|`user_id`    | integer       |    FK, not null |
|`createdAt`           | timestamp       |    not null |
|`updatedAt`           | timestamp       |    not null |

`hasMany: PackageFaces`
`belongsTo: User`


# `PackageFace`
| name        | data-type           | details  |
| ------------- |:-------------:| -----:|
| `id`            | integer       | PK, not null, unique |
|`side`    | text       |    not null |
|`color`    | text       |    allow null |
|`package_design_id`    | float       |    FK, not null |

`belongsTo : SavedPackageDesign`
`hasOne : TextStyle`
`hasOne : ImageStyle`


# `ImageStyle`
| name        | data-type           | details  |
| ------------- |:-------------:| -----:|
| `id`            | integer       | PK, not null, unique |
|`url`    | text       |    not null |
|`cover` (size)   | text       |    not null |
|`package_face_id`  | integer       |    FK, not null |

`belongsTo : PackageFace`

# `TextStyle`
| name        | data-type           | details  |
| ------------- |:-------------:| -----:|
| `id`            | integer       | PK, not null, unique |
|`text`    | text       |    not null |
|`font-size`   | integer       |    not null |
|`font-family`   | text       |    not null |
|`color`   | text       |    not null |
|`package_face_id`  | integer       |    FK, not null |

`belongsTo : PackageFace`