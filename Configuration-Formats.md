Qaz supports configuration files written in the following formats:

- YAML
- [HCL](https://github.com/hashicorp/hcl)
- JSON

Which to format to use is entirely up to the user, however, there a limitations/disadvantages to each format, making echo more suited for a particular deployments.


# JSON

JSON is self-describing and easy to understand (_in small doses_). It serves as a configuration format on various projects and fronts many many APIs.

__Advantages__:

- Well supported, there are a ton of JSON examples and validation tools online
- Familiar syntax
- Able to represent complex data types, Lists, Maps(_dictionaries_), Strings, Integers, Bool

__Disadvantages__:

- Does not support comments
- Does not support non-String keys (_eg: 1: "one"_)
- Can become difficult to read/manage in larger more verbose documents

__Use Cases__:

- Smaller, non-complex deployment configuration files
- API config sources, that is, when using __AWS Lambda__ or __HTTP(s)__ APIs as a source for configuration


# HCL

[HCL](https://github.com/hashicorp/hcl) stands for Hashicorp Configuration Language and was created to be a best of both worlds configuration language for their projects.

__Advantages__:

- Supports comments
- Familiar & easy to read syntax (_even at scale_)
- Easily adapted if you've worked with _HashiCorp_ stuff before

__Disadvantages__:

- Not as widely used as JSON/YAML, support may be difficult to come-by beyond the Github project page
- (_@the time of writing_) Unable to represent _nested Maps_, that is, a Map within a Map. HCL instead seems to create a List within the Map.

__Use Case__:

- Great for more Array/List oriented configuration files
- Readability is less affected at scale making HCL a great format for larger configuration files


# YAML

YAML is a human readable structured data format, used extensively for configuration files and templates in various projects.


__Advantages__:

- Well supported, there are various examples on syntax as well as validation tools available online.
- Able to represent complex data types, Lists, Maps(_dictionaries_), Strings, Integers, Bool
- Supports non-String keys (_eg: 123: "one two three"_)
- Semi-Readable at scale
- More forgiving syntax and easy to learn, read and adapt.

__Disadvantages__:

- Can become tedious and verbose at scale
- Encourages more complex data structures which can result in more complex templates


__Use Case__:

- Great for all standard projects of any size
- Projects that require complex data-types and non-String keys
