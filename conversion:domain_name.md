See [[conversion:Enhancement]].

### Example

    conversion:domain_name "AgencyBudgetDistribution";

### Effects

* Types the subject row.
* changes the local name of the subject row's URI (`from thing_2` to `agencyBudgetDistribution_2`). For more control of the local name or the full URI of the subject, see [[conversion:domain_template]].
* asserts a `con:preferredURI` from the `thing_2` row instance to (e.g.) `agencyBudgetDistribution_2`. This *was* `owl:sameAs`, but has been withdrawn in favor of `con:preferredURI`.

### Datasets that use this enhancement