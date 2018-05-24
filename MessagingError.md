# Error Codes

The following is a list of all the error codes that can be returned by the Apigo API - Messaging.

| Name                             | Code  | Description                          |  
|----------------------------------|-------|--------------------------------------|  
| `IllegalSenderNumber`	       	   |  1001 | illegal sender number.               |   
| `MissingSenderNumber`	           |  1002 | missing sender number.               |  
| `DontHaveActiveSenderList`	   |  1003 | don't have any active sender list.   |  
| `SenderAlreadyExist`             |  1004 | sender number already exist.         |  
| `MissingRecipientNumber`	       |  1005 | missing recipient number.            |  
| `IllegalRecipientNumber`         |  1006 | illegal recipient number.            |  
| `InvalidParamsFormat`            |  1007 | invalid params format.               |  
| `ObjectParamsMustBeString`	   |  1008 | object value params must be string.  |  
| `MissingContentMessage`          |  1009 | missing message content.             |  
| `OverLimitContent`          	   |  1010 | max length of body is 160.           |  
| `MissingTemplateId`	           |  1011 | missing templateId.                  |
| `InvalidTemplateId`              |  1012 | invalid template id.                 | 
| `InactiveTemplate`	           |  1013 | inactive template.                   |  
| `SensitiveWord`	               |  1014 | message contain sensitive word.      |
| `IllegalNotifyUrl`	           |  1015 | illegal notify url.                  |
| `DontHaveActiveGroupList`        |  1016 | don't have any active group list.    |
| `MissingGroupName `              |  1017 | missing group name.                  |
| `MissingMsgType`                 |  1018 | missing message type.                |
| `InvalidMsgType`                 |  1019 | invalid message type.                |
| `OtherCause`                 	   |    -1 | custom errors.                       |


