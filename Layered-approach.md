In this approach, the CTI data specifications (STIX and CybOX) are represented in 3-4 layers:

* A platform-independent data model
* A bound data model
* One or more "mix-ins", independent of the CTI objects
* Many interface control data models

# Definition

### Independent Data Model
The Twigs data model is defined using a representation-independent format. The top-level objects are described in terms of the actual data elements that describe the data itself. In other words, things like IDs, versioning, marking, and other metadata are not included.

The data model also describes relationships between the top-level types, including the vocabulary.

The independent data model could be used as inspiration for designs but is not directly implemented in tooling. It does not require fields and has no compliance requirements.

### Bound data model

Each top-level object in the data model is bound to JSON via the JSON-binding specification. This contains all of the fields from the independent data model plus the implementation messiness: IDs, timestamps, etc.

The binding is applied to all top-level objects identically. So, for example, all top-level objects will have IDs, timestamps, etc.

Much like the independent data model, the bound data model is not implemented in tooling. It DOES, however, require certain fields and interfaces must comply with the bound data model.

### Mix-ins

Potentially, we could support other "mix-in" capabilities in certain interfaces. For example, a versioning "mix-in" would allow versioning on that interface. A data markings mix-in could support data markings.

This is not fully thought through.

### Interface Control

Finally, interfaces are defined that reference top-level constructs and describe how they are exchanged. Some of these interfaces (e.g. accept indicators) would be defined by the CTI standard while others would be defined by individual tools implementing the standard.

Interfaces would almost certainly be tied to TAXII messages/channels/whatever. Tools would assert compliance against interfaces (as either producer or consumer).

# Example

As an example, think about incident response.

### Independent Data Model

The independent data model defines the top-level constructs *independent of this process*:

- Incident (simplified for this example)
  - Properties
    - Title
    - Description
    - Status
    - Activity
  - Relationships
    - related: Incident
    - leveraged: TTP
    - attributed: Threat Actor, Campaign
- TTP
  - Properties
    - Title
    - Description
    - Etc.
  - Relationships
    - related: TTP
    - suggested: COA
- Etc.

### Bound Data Model

The bound data model, again defined independent of this use case, describes the messy implementation details of each top-level object:

- ID
- Created_At
- Updated_At
- Information_Source

### Mix-ins

Mix-ins are defined separate from the specific use case but applied only to relevant interfaces. For example, this use case would require:

- Handling
- Versioning

Other use cases (returning sightings) may not require versioning. The actual implementation of this would be a combination of extra data model fields and a specification for how those fields must be handled. It may even wrap some of the top-level objects.

### Interface Control

The interfaces required for incident response might be:

#### Share Incident

**Mechanism: Push**  
**Params: N/A**

Specifies the sharing of a single incident. Includes the handling and versioning mixins.

**TODO: What about related constructs? Are they passed at the same time, or do you just pass the relationships and require them to go back for the details?**

The definition would be something like:

```json
{
  "incident": { "object": "/stix/incident" },
  "relationships": { "array": "/stix/relationship" },
  "versioning": { "object": "/base/versioning" },
  "marking": { "object": "/base/marking" }
}
```

An example:

```json
{
  "incident": {
    "id": "1234",
    "title": "Some incident",
    "status": "Open"
  },
  "relationships": [
    {
      "from": "1234",
      "to": "4321",
      "type": "indicated"
    }
  ],
  "versioning": {
    "version": "1"
  }
}
```

#### Request COAs

**Mechanism: Query**  
**Params: Array<TTP ids>**

Specifies the request for COAs relevant to a given set of TTPs (and how applicable they are, based on relationships).

**TODO: Is this a good idea? Notice that not all data fields are defined in the high-level model**

Response would be something along the lines of:

```json
{
  "courses_of_action": { "object": "/stix/course_of_action" },
  "relationships": { "array": "/stix/relationship" },
  "marking": { "object": "/base/marking" }
}
```