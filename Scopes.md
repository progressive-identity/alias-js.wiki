A scope is a string representing the scope of resources a client can access to.
They are given when a client asks for authorization to access certain resources.
It has the following form:

    provider.path.to.resource[filter_1,filter_2,...].{field_a,field_b,...}

which points to:

- resources provided by the provider `provider`,
- whose parent path is `path.to.resource`,
- filtered by all conditions `filter_1`, `filter_2`, ... which have to be true (else filtered out),
- and whose fields `field_a`, `field_b`, ... may be read and/or written.

Here are some special scope construction:

    // special case: no filters
    provider.path.to.resource.{field_a,field_b,...}

    // special case: all fields required
    provider.path.to.resource[filter_1,filter_2,...].*

    // special case: no filters and all fields required
    provider.path.to.resource.*

For example, the scope `google.photos.*` points to all Google Photos and all its
fields. `google.photos[date>2018,date<2019].{long,lat}` points to the
geolocalization data (fields long and lat) of all Google Photos taken in 2018.

Alias is agnostic of the resource models. An "Alias processor" is a software
aware of the model of a set of resources and when run, generates a mapping from
each resource to its scope. This mapping is stored in an index and is read by
the resource server when handling a resource access request.

A Alias processor is packaged in a (Docker) container, spawned on demand when a
new set of resources is created/modified.
