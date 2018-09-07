As of commit 1217a7c4 (2018-09-05), the implementation of the "merge and deconflict" logic is inspired heavily by the [ptmatch project](https://github.com/mitre/ptmatch). The way it works is to traverse two objects to produce "maps" and then compare those maps. 

Example:
 `{ a: 1, b: 2, c: { d: '3' }, e: [4, 5, 6] }` becomes `{ 'a' : 1, 'b' : 2, 'c.d' : '3', 'e.0' : 4, 'e.1': 5, 'e.2': 6 }`. That map compared with `{ 'a' : 0, 'b' : 2, 'c.d' : '3', 'e.0' : 6, 'e.1': 5, 'e.2': 7, 'e.3': 8 }` results in a conflict set: `['a', 'e.0', 'e.1', 'e.3']`.

The implementation is completely generic, meaning no special logic is applied for any resource type, and the only field types with special handling are doubles (a global epsilon is used to compare doubles) and dates (two dates are equal if they refer to the same day, time of day is ignored).

### Issues

After some review and testing of this algorithm, a few issues present themselves:

 - Arrays: arrays are compared by index, meaning order matters, ex [0, 1, 2] is different from [1, 2, 0]. In some cases this may be appropriate, but not always. 
 - Certain fields are impossible to merge: IDs and references are generally unique to their originating system and cannot be compared. Data types such as [Claim](http://hl7.org/fhir/STU3/claim.html) that are reference-heavy are almost impossible to meaningfully compare.
 - No accounting for code "equivalence" beyond strict equality: SNOMED for example is hierarchical, for instance 73211009 "Diabetes mellitus" is a parent of 1481000119100 "Diabetes mellitus type 2 without retinopathy". Major conditions that may be tracked across multiple providers could realistically be recorded with slightly different codes. Also no accounting for similar codes across different code systems (ex ICD-9 250.00 "Diabetes mellitus without mention of complication, type II or unspecified type, not stated as uncontrolled.").
 - All fields are considered independently: certain fields, such as code fields, require other fields as well for full context. Ex comparing codes is meaningless without knowledge of the system.
 - No distinction in the importance of fields: certain fields, such as code, are so fundamental to the resource such that if two are not equivalent they should immediately be rejected for a potential match. 
 - Boilerplate: Many resources have a lot of fields that are likely to be consistent across multiple resources, so comparing these isn't valuable
 - Categories (for lack of a better term) : Fields such as categories that an end user is unlikely to care about or have enough context to distinguish between conflicting values, for instance Observation.category or Condition.severity 
 - FHIR "options": certain fields have options for what type they can be, for example Condition.onset[x] (onsetDateTime, onsetAge, onsetPeriod) -- the algorithm will consider these to be different fields.
 - Date handling: No consideration for "close enough" or overlapping ranges. For conditions that are significant enough to be tracked by multiple providers (for instance diabetes) there is the potential for dates to vary.

Other "gotchas" to be aware of:

 - Two resources from the same source should never be merged and so shouldn't be considered for deconfliction. (i.e., if the original source considers them distinct, we should too)
 - Certain resource types are more likely than others to be duplicated across sources. Conditions and allergies being tracked across providers would not be uncommon. Multiple different providers having identical Observations is unlikely but possible. Different clinical organizations tracking the same Encounter wouldn't make sense. 

### Recommendations

To address these limitations, I propose the following:

 - Extend the concept of "equivalence" to additional types. The reference implementation shouldn't contain all of SNOMED to handle code hierarchies, but being aware of the possibility is important. (Level of Effort: low)
 - Context awareness to mark certain fields as more or less important. (Level of Effort: medium)
 - Implement the ability to consider multiple fields together, for example start date and end date, code and system. (Level of Effort: medium)
 - Implement index-agnostic array comparison. (Level of effort: medium-high. May not be feasible without significant modifications to the algorithm)
 - TBD
