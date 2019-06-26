You may receive this error during an API call if you apply this attribute to a property whose type does not have a default constructor.  We will look into further into this issue, but be sure that the property type has a default constructor.

Bad:
[RequiredNonDefault]
public string CertificationId { get; set; }

Good:
[RequiredNonDefault]
public Guid CertificationId { get; set; }