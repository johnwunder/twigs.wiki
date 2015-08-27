In this approach, the CTI data specifications (STIX and CybOX) are represented in 3-4 layers:

* An abstract data model, containing only domain information
* A (single) binding of each object in that data model to an implementation in JSON
* Many message definitions

# Abstract Data Model
Each top-level object in the Twigs data model is defined in a representation-independent format. These definitions include the properties of that object and the relationships from that object to other top-level objects.

The abstract data model has no conformance requirements and is never implemented in tooling. In practice, this might be more a way of talking about the data model than actually publishing it...it keeps analysts working at the "what to represent" level and developers at the "how to move data around" level.

As an example:

__incident__
* Properties
  * title
  * description
  * status
  * affected_assets (sub-object)
  * external_ids
  * activity (sub-object)
* Relationships
  * attributed-to: threat_actor, campaign
  * equivalent-to: incident
  * leveraged-ttp: malware, attack-pattern
  * suggested-coa: coa

*exact fields are just an example*

# Bound data model

Each top-level object in the data model is bound to JSON via the JSON-binding specification. This contains all of the fields from the independent data model plus the associated implementation details. For example, it would contain something like:

* id
* version
* timestamp
* markings
* information_source

*exact fields are just an example*

The binding is applied to all top-level objects identically. Indicators get the same implementation fields as campaigns, threat actors, COAs, etc.

Much like the independent data model, the bound data model is not implemented in tooling. It does, however, have conformance requirements (e.g. required fields) that are inherited by interfaces referencing the data model.

# Messages

Finally, messages are defined using the constructs from the bound data model. Messages are either one-way (i.e. a push) or two-way (query/response).

Messages could either be defined in STIX and referenced by TAXII or just defined in TAXII. At some level it doesn't matter because it's all CTI.

An example one-way message:

__Share Campaign__  
campaign: *directly embed campaign from the bound data model*  
relationships: *array of relationships directly from the bound data model*  