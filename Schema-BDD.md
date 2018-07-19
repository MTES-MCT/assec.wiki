**[zones](https://github.com/MTES-MCT/assec/blob/master/graph/src/mongodb/_zones.js)**
- **name** `String`
- **shortname** `String`
- **order** `Int`
- **geojson** `String`
- **description** `String`
- **alerte**
  - situation `ID` _(suos)_
  - end_date `Date`
  - start_date `Date`
- **department** `ID` _(departments)_
- **mtime** `Date`
- **ctime** `Date`

- *label `${this.shortname} - ${this.name}`
- *slug `slugify(${this.label})`

**[suos](https://github.com/MTES-MCT/assec/blob/master/graph/src/mongodb/_suos.js)**
- **label** `String`
- **order** `Int`
- **department** `ID` _(departments)_
- **mtime** `Date`
- **ctime** `Date`

- *slug `slugify(${this.label})`