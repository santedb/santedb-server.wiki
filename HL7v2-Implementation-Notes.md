SanteDB support HL7v2.5 messages, and will convert other message versions to 2.5 before continuing processing. HL7v2.5 was selected because it retains useful features while maximizing compatibility.

# Security 
SanteDB has additional security measures which require special profiling of v2 messages. For HL7v2 messaging, SanteDB establishes a userless session (Device/Application principal only). The method which SanteDB uses for this depends on the configuration option (see below):

```
<marc.hi.ehrs.svc.messaging.hapi security="None|Msh8|Sft4">
...
```

Note that unless ```security="None"``` you must configure SecurityDevice and SecurityApplication instances according to the instructions below.

## When using SLLP (SSL + LLP)
When using SLLP transport, the configuration is as follows:

| Property | SecurityDevice | SecurityApplication |
|-|-|-|
| Name | MSH-3|MSH-4 | MSH-3 |
| Secret | X509 Thumprint | SFT-4 when Sft4 security is used |
| | | MSH-8 when Msh8 security is used |

## When using LLP
When using LLP or regular TCP transport for HL7v2 messages, the configuration properties are as follows:

| Property | SecurityDevice | SecurityApplication |
|-|-|-|
| Name | MSH-3|MSH-4 | MSH-3 |
| Secret | MSH-8 | SFT-4 when Sft4 security is used |
| | | MSH-8 when Msh8 security is used |

For example, if you have device TEST_HARNESS|TEST with secret DEVICESECRET and application TEST_HARNESS with secret APPLICATIONSECRET your HL7v2 message at minimum would be:

```
MSH|^~\&|TEST_HARNESS|TEST||||DEVICESECRET|||
SFT||||APPLICATIONSECRET
```

## Using Session IDs
If you already have an established user session (from OAUTH or some other mechanism), you can contact the SanteDB instance using either SLLP or LLP with a session identifier in MSH-8. Note the session must be valid and must be the value of access_token in the OAUTH response.

```
MSH|^~\&|TEST_HARNESS|TEST||||sid://E126DB753B3E044D8E80371E00A8170155989B0C5CF1BEB28BBD528F75146D65294289D97EE7EB6AD13EBBC301A16CA6|||
```
