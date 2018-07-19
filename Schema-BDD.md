**[zones](https://github.com/MTES-MCT/assec/blob/master/graph/src/mongodb/_zones.js)**
- **name** `String`
- **shortname** `String`
- **order** `Int`
- **geojson** `String`
- **description** `String`
- **alerte**
  - situation `ObjectId` _(suos)_
  - end_date `Date`
  - start_date `Date`
- **department** `ObjectId` _(departments)_
- **createdAt** `Date`
- **updatedAt** `Date`

- *label `${this.shortname} - ${this.name}`
- *slug `slugify(${this.label})`

**[suos](https://github.com/MTES-MCT/assec/blob/master/graph/src/mongodb/_suos.js)**
- **label** `String`
- **order** `Int`
- **department** `ObjectId` _(departments)_
- **createdAt** `Date`
- **updatedAt** `Date`

- *slug `slugify(${this.label})`

**[subscribers](https://github.com/MTES-MCT/assec/blob/master/graph/src/mongodb/_subscribers.js)**
- **email** `String`
- **preferences**
  - department `ObjectId` _(departments)_
  - origines `String` _(suos)_
  - usages `ObjectId` _(suos)_
  - order `Int`
  - **latlng**
    - lat `String`
    - lng `String`
 - **createdAt** `Date`
 - **updatedAt** `Date`

- *slug `slugify(${this.label})`