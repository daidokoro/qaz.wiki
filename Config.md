Qaz uses a main _config.yml_ file as its source-of-truth. The file tells it what stacks it controls and the values to pass to those stacks.

Below we have a basic Qaz config.

```yaml

region: "eu-west-1"

project: "daidokoro"

global:

stacks:

  # Vpc stack
  VPC:
    source:
    profile: lab
    cf:
      cidr: 10.10.0.0/16

```

Note: Config files do not need to be named `config.yml` Qaz will look for this filename by default if no config is specified. When config is named differently, you can specify the config file using the `-c --config` flags.

### Keywords:

Qaz utilises special keywords for defining additional functionality.

__region__:

Defines the Region to deploy stacks


__global__:

Values defined under Global are accessible across all stacks. _This feature was added for uniformity rather than necessity. Qaz uses a single config file, all values defined under any stack are accessible to all._

__parameters__:

Stack parameters to pass when deploying can be listed under this keyword. Read more on AWS Cloudformation Stack Parameters [See Here](http://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/parameters-section-structure.html)

_Example:_
```yaml
stackname:
  parameters:
    - password: password123
```

__depends_on__:

Use this keyword to define a dependency chain by listing stack dependencies. With this keyword, you can explicitly say one stack relies on another or several others.

_Example_:
```yaml
elb-stack:
  depends_on:
    - vpc-stack
    - securitygroup-stack
```

__policy__:

The _policy_ keyword is used to set the stack update policy when deploying a stack. If this value is empty or not set, then the stack is created without an update policy.

_Example:_
```yaml
stacks:
  vpc:
    # stack policy - url or raw json can be specified here
    policy: https://s3-eu-west-1.amazonaws.com/daidokoro-dev/policies/stack.json
```

__cf__:

All Cloudformation values are defined under this keyword. There is no limitation on how values should be structured as long as they adhere to YAML syntax.

_Example:_
```yaml
stacks:
  vpc-stack:
    cf:
      cidr: 10.10.0.0/16
      subnets:
        - 10.10.10.0/24
```

__stacks__:

All Cloudformation Stacks are defined under this value, keywords such as __depends_on__, __parameters__ & __cf__ will only work under stacks followed by the stackname.

_Example:_
```yaml
stacks:
  vpc:
    depends_on:
    paramters:
    policy:
    cf:
```
