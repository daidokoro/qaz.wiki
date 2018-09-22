Custom Template Functions expand the functionality of Go's Templating library by allowing you to execute external functions to retrieve additional information for building your template.

Qaz supports all the Go Template functions as well as some custom ones.

Qaz has two levels of custom template functions, these are __Gen-Time__ functions and __Deploy-Time__ functions.

--

## Gen-Time Template Functions

Gen-Time functions are functions that are executed when a template is being generated. These are handy for reading files into a template or making API calls to fetch values.

Here are some of the Gen-Time functions available... more to come:

---
__cat__

A template function for reading values from an external file into a template.

_Example:_


`{{ "path/to/myfile.txt" | cat }}` _or_ `{{ cat "path/to/myfile.txt" }}`

Returns the value of myfile.txt under the files directory

---

__s3_read__

As the name suggests, this function reads the content of a given s3 key and writes it to the template.

Example:


`{{ "s3://mybucket/key" | s3_read }}` _or_ `{{ s3_read "s3://mybucket/key" }}`

Writes the contents of the object to the template

---

__GET__

GET implements http GET requests on a given url, and writes the response to the template.

Example

`{{ "http://localhost" | GET }}` _or_ `{{ GET "http://localhost" }}`

---

__invoke__

Invokes a Lambda function and stores the returned value with the template.

Example

```
{{ invoke "function_name" `{"some_json":"some_value"}` }}
```

_Note:_ JSON passed inside a template function needs to be wrapped in back-ticks.

---

__kms_encrypt__

Generates an encrypted Cipher Text blob using AWS KMS

Example

```
{{ kms_encrypt kms.keyid "Text to Encrypt!" }}
```

---

__kms_decrypt__

Decrypts a given Cipher Text blob using AWS KMS

Example

```
{{ kms_decrypt "CipherTextBlob" }}
```

_Note_: The encryption functionality does require some understanding of AWS KMS. The kms_encrypt creates a Cipher Text Blob from the given text. The Cipher holds metadata that allows it to be decrypted without giving the Key ID. It can however, only be decrypted using an AWS profile with access to the Key ID used to encrypt.

[See Here](http://docs.aws.amazon.com/kms/latest/developerguide/crypto-intro.html) for more information on KMS CipherTextBlob and Encryption terminology.

---

__mod__ _@thorstenhuhn_

Gen-Time function for Modulus Division within templates. I.e Returns the remainder of an uneven division. 

Example:

```
{{ mod 7 3 }} returns --> 1
```

---

__seq__ _@thorstenhuhn_

Gen-Time function for sequence iteration. I.e Iteration over a given range.

Example:

```yaml
{{ range $i, $seq := seq 1 5 }}
  MyInstance{{ $seq }}:
    Type: AWS::EC2::Instance
    ...
{{ end }}
```

---

__Gen-Time functions in Action__

[![asciicast](https://asciinema.org/a/9ajsz8rs5tfqs5aie0lzalye1.png)](https://asciinema.org/a/9ajsz8rs5tfqs5aie0lzalye1?speed=2)


---

## Deploy-Time Template Functions

Deploy-Time functions are run just before the template is pushed to AWS Cloudformation. These are handy for:
- Fetching values from dependency stacks
- Making API calls to pull values from resources built by preceding stacks
- Triggering events via an API call and adjusting the template based on the response
- Updating Values in a decrypted template


Here are some of the Deploy-Time functions available... more to come:

---

__stack_output__

stack_output fetches the output value of a given stack and stores the value in your template. This function uses the stack name as defined in your project configuration

Example
```
# internal-stackname::output

<< stack_output "vpc::vpcid" >>
```

---

__stack_output_ext__

stack_output_ext fetches the output value of a given stack that exists outside of your project/configuration and stores the value in your template. This function requires the full name of the stack as it appears on the AWS Console.

Example
```
# external-stackname::output

<< stack_output_ext "external-vpc::vpcid" >>
```


__Important!:__ When using Deploy-Time functions the Template delimiters are different: `<< >>` Qaz identifies items wrapped in these as Deploy-Time functions and only executes them just for before deploying to AWS.

---

The following are also accessible as Deploy-Time functions:
 - s3_read
 - invoke
 - GET
 - kms_decrypt
 - kms_encrypt

---

__Deploy-Time Functions in action__

[![asciicast](https://asciinema.org/a/0majlnrc679p2pkzuacefw9x5.png)](https://asciinema.org/a/0majlnrc679p2pkzuacefw9x5?speed=2)



__Deploy/Gen-Time Function - Lambda Invoke__

[![asciicast](https://asciinema.org/a/3ypatju41o90332nl31dnnoof.png)](https://asciinema.org/a/3ypatju41o90332nl31dnnoof?speed=2)

--
