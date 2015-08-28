In this approach, the CTI data specifications (STIX and CybOX) are represented in 3 layers:

* An abstract data model, containing only cybersecurity domain information
* A (single) binding of each object in that data model to an implementation in JSON, containing all fields from the abstract data model plus additional implementation details common to all top-level objects
* Many message definitions that leverage the bound data model objects and combine them in various ways

# Abstract Data Model
Each top-level object in the Twigs data model is defined in a representation-independent format. These definitions include:

* the properties of that object
* the relationships from that object to other top-level objects
* required fields

The abstract data model has no conformance requirements and is never directly implemented in tooling.

## Example

__incident__
* Properties
  * title (text)
  * description (text)
  * status (text, open or closed)
  * affected_assets (sub-object)
  * external_ids (list of strings)
  * activity (sub-object)
* Relationships
  * attributed-to: threat_actor, campaign
  * equivalent-to: incident
  * leveraged-ttp: malware, attack-pattern
  * suggested-coa: coa

*this is an example, pay no attention to the exact fields and relationships*

## Motivation

In the current STIX "abstract" data model there are many implementation details: versioning, IDs, data markings. This violates separation of concerns: the abstract incident object should only care about domain information, not how it gets versioned.

It also makes it easier to drive feedback at the appropriate level: analysts focus on the abstract data model (and define requirements for the implementation), developers focus on the implementation details.

## Issues/Concerns

* References: How do you specify an ID relationship if the ID is in the implementation details? *Solved by using observable_ref as the field name rather than ID*
* It's difficult to inject implementation details lower than the top-level object in this approach. Things get messier.

# Bound data model

Each top-level object in the data model is bound to a specific JSON representation via the JSON-binding specification. This contains all of the fields from the abstract data model for that object plus implementation details common to all top-level objects.

This is not an exact list, but the bound data model would contain something like:

* id
* version
* timestamp
* markings
* information_source

The binding is applied to all top-level objects identically. Indicators get the same implementation fields as campaigns, threat actors, COAs, etc.

Much like the independent data model, the bound data model is not implemented in tooling and has no conformance requirements.

## Example

In JSON Schema, the above incident could look something like:

```JSON
{
  "properties": {
    "id":                 {"type": "string"},
    "version":            {"type": "integer"},
    "marking_refs":       {"type": "array",
                            "items": {"type": "string"}},
    "information_source": {"type": "object"},
    "title":              {"type": "string"},
    "description":        {"type": "string"},
    "status":             {"type": "string",
                            "enum": ["open", "closed"]},
    "affected_assets":    {"type": "object"},
    "external_ids":       {"type": "array",
                            "items": {"type": "string"}},
    "activity":           {"type": "object"}
  }
}
```
    
## Motivation

Defining top-level objects once (rather than individually in messages) means they're implemented identically across all message types. It also allows for re-use to create message types that are not defined by the CTI specifications.

# Messages

Finally, messages are defined using the constructs from the bound data model. Messages are either one-way (i.e. a push) or two-way (query/response). Query/response messages may have parameters that are represented outside of the actual CTI data model. All messages could inherit common attributes, like a list of markings or information sources.

Implementation of Twigs takes place entirely at the message level. Twigs itself defines core messages that are conformed to individually and can be extensible to support new message types.

## Example

An example one-way message:

### Share Campaign

**Docs:** Unsolicited push of a campaign and any relevant relationships. Relationships in the list MUST all originate from the campaign.  
**Request Params:** N/A  
**Response**  
```json
{
  "campaign": {"$ref": "/stix/campaign"},
  "relationships": {
    "type": "array",
    "items": {
      "type": {"$ref": "/stix/relationship"}
    }
  },
  "markings":{ 
    "type": "array",
    "items": {
      "type": {"$ref": "/stix/marking"}
    }
  }
}
```

An example query/response message:


### Request COAs

**Docs**: Requests the list of COAs applicable to the passed TTP IDs. Returns the full list of applicable COAs as well as a list of relationships. The relationships MUST be `suggested-coa` with a `from` of a TTP in the passed list and a `to` of a COA in the response COAs. These relationships are used to done applicability of the COA to which TTPs.  
**Request Params:** ```ttps=array<ttp id>```  
**Response**  
```json
{
  "courses_of_action":{ 
    "type": "array",
    "items": {
      "type": {"$ref": "/stix/course-of-action"}
    }
  },
  "relationships": {
    "type": "array",
    "items": {
      "type": {"$ref": "/stix/relationship"}
    }
  },
  "markings":{ 
    "type": "array",
    "items": {
      "type": {"$ref": "/stix/marking"}
    }
  }
}
```

## Motivation

By tying conformance to specific message types you ensure that tools can state **exactly** what they support. This also helps prevent the "I don't know where to start" problem: because support is tied to messages you can just say "start at relevant messages".

This also allows for easy specification of "profiles"...because a profile is simply a message type or set of message types. The downside is you can't conform to STIX as a whole, though I would argue you can't really do that anyway now so it's not a downside compared to any realistic scenario.

## Issues/Challenges

* How do messages relate to TAXII channels and groups?
* Is the approach too complicated? Potentially, but I think that can be mitigated by transparently including the higher layers in the lower layers so people implementing the lower layers don't even really need to know the high layers exist. This could be done automatically if we use compatible modeling tools.