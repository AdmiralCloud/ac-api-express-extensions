## [1.1.53](https://github.com/admiralcloud/ac-api-express-extensions/compare/v1.1.52..v1.1.53) (2026-11-29 15:20:29)


### Chores


* **App:** Updated packages | MP | [30e541d3228aa75d5c4a0875a1c460f62e9f585e](https://github.com/admiralcloud/ac-api-express-extensions/commit/30e541d3228aa75d5c4a0875a1c460f62e9f585e)    
Updated packages  
Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>
## [1.1.52](https://github.com/admiralcloud/ac-api-express-extensions/compare/v1.1.51..v1.1.52) (2026-11-29 15:04:20)


### Bug Fix


* **Misc:**  Match nested property actions case-insensitively | MP | [491ecda2fb28c91432fbe5ad298e82c521ad8cad](https://github.com/admiralcloud/ac-api-express-extensions/commit/491ecda2fb28c91432fbe5ad298e82c521ad8cad)    
Match nested property actions case-insensitively in mapFieldDefinition. Add sanitizer and prepareDocumentation tests for camelCased actions and nullAllowedFor. Clarify in the README how required/requiredFor behave in the sanitizer versus the APIdoc output.  
Related issues: [browse/AC-9419#AC-9419](https://admiralcloud.atlassian.net/browse/AC-9419) Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>
* **Misc:**  Normalize action case in apiDoc lookups | MP | [bc113edd72c80c45b3d6c9e4d9d4519546a8d9d4](https://github.com/admiralcloud/ac-api-express-extensions/commit/bc113edd72c80c45b3d6c9e4d9d4519546a8d9d4)    
Make all action-based lookups in prepareDocumentation, mapFieldDefinition, processFields and fieldDefinition case-insensitive, including examples, response type, enumFor and iamPermissionsFor. Add tests for camelCased actions and document the For/non-For property semantics in the README.  
Related issues: [browse/AC-9419#AC-9419](https://admiralcloud.atlassian.net/browse/AC-9419)
* **sanitizer:** Normalize action case in apiDoc field definitions | MP | [8c9d4d8fa3619f25aa288ba4ab52c2d2cbc36db2](https://github.com/admiralcloud/ac-api-express-extensions/commit/8c9d4d8fa3619f25aa288ba4ab52c2d2cbc36db2)    
Normalize action case in apiDoc field definitions (requiredFor, nullAllowedFor, descriptions)  
Related issues: [browse/AC-9419#AC-9419](https://admiralcloud.atlassian.net/browse/AC-9419)
### Chores


* **App:** Updated packages | MP | [145eb2326dec3163fad444e20fdcf8bd77273cc2](https://github.com/admiralcloud/ac-api-express-extensions/commit/145eb2326dec3163fad444e20fdcf8bd77273cc2)    
Updated packages  
Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>
* **Misc:** Updated packages | MP | [2866425bda256a923013dff5be059badc299ae89](https://github.com/admiralcloud/ac-api-express-extensions/commit/2866425bda256a923013dff5be059badc299ae89)    
Updated packages  
Related issues: [browse/master#master](https://admiralcloud.atlassian.net/browse/master)
### Chores


* **App:** Removed test exit code fallback | MP | [8d163fae70f4fbe768a4a01efdedd32b8f77501b](https://github.com/admiralcloud/ac-api-express-extensions/commit/8d163fae70f4fbe768a4a01efdedd32b8f77501b)    
Removed the || : fallback from the test script so failing tests make yarn test fail.  
Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>
## [1.1.51](https://github.com/admiralcloud/ac-api-express-extensions/compare/v1.1.50..v1.1.51) (2026-10-16 15:23:09)


### Bug Fix


* **App:** Package updates | MP | [de45c86f418ceee5ca501599b9c503be486dc9b0](https://github.com/admiralcloud/ac-api-express-extensions/commit/de45c86f418ceee5ca501599b9c503be486dc9b0)    
Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>
## [1.1.50](https://github.com/admiralcloud/ac-api-express-extensions/compare/v1.1.49..v1.1.50) (2026-10-06 17:04:47)


### Bug Fix


* **allParams:** Minor fix after code review | MP | [776be3bf300e6dc62262c0421f361cad47e5cc82](https://github.com/admiralcloud/ac-api-express-extensions/commit/776be3bf300e6dc62262c0421f361cad47e5cc82)    
Fixed an issue with empty strings  
Related issues: [browse/AC-9304#AC-9304](https://admiralcloud.atlassian.net/browse/AC-9304)
* **allParams:** Skip JSON parsing of empty text/plain body | MP | [69b94ed4a6801165d0a0f1093ac2df441e339b21](https://github.com/admiralcloud/ac-api-express-extensions/commit/69b94ed4a6801165d0a0f1093ac2df441e339b21)    
Skip JSON parsing of empty text/plain body  
Related issues: [browse/AC-9304#AC-9304](https://admiralcloud.atlassian.net/browse/AC-9304)
* **allParams:** Fix allParams parsing invalid text/plain body into character keys | MP | [640f36472d1780b32fc342033e9a69d98791f12f](https://github.com/admiralcloud/ac-api-express-extensions/commit/640f36472d1780b32fc342033e9a69d98791f12f)    
Fix allParams parsing invalid text/plain body into character keys  
Related issues: [browse/AC-9304#AC-9304](https://admiralcloud.atlassian.net/browse/AC-9304)
### Tests


* **Misc:** Improved test coverage | MP | [70b783c58320eaa1a797dc71d88e15a9341b5c09](https://github.com/admiralcloud/ac-api-express-extensions/commit/70b783c58320eaa1a797dc71d88e15a9341b5c09)    
Added more tests  
Related issues: [browse/master#master](https://admiralcloud.atlassian.net/browse/master)
### Chores


* **Misc:** Updated packages | MP | [0b06cd93d09002b664d8d37c7b8df69cffb97915](https://github.com/admiralcloud/ac-api-express-extensions/commit/0b06cd93d09002b664d8d37c7b8df69cffb97915)    
Updated packages  
Related issues: [browse/master#master](https://admiralcloud.atlassian.net/browse/master)
## [1.1.49](https://github.com/admiralcloud/ac-api-express-extensions/compare/v1.1.48..v1.1.49) (2026-09-27 13:49:47)


### Chores


* **Misc:** Updated packages | MP | [715ccabca23c87262ed65422672fcb91e5f16e44](https://github.com/admiralcloud/ac-api-express-extensions/commit/715ccabca23c87262ed65422672fcb91e5f16e44)    
Updated packages  
Related issues: [browse/master#master](https://admiralcloud.atlassian.net/browse/master)
## [1.1.48](https://github.com/admiralcloud/ac-api-express-extensions/compare/v1.1.47..v1.1.48) (2026-09-21 07:54:39)


### Bug Fix


* **sanitizer:** Add filterResponseByPermissions for IAM-gated response fields | MP | [3c7e3a4318841235b9b77a21e1e44725dfff9395](https://github.com/admiralcloud/ac-api-express-extensions/commit/3c7e3a4318841235b9b77a21e1e44725dfff9395)    
Add filterResponseByPermissions for IAM-gated response fields  
Related issues: [browse/AC-9238#AC-9238](https://admiralcloud.atlassian.net/browse/AC-9238)
* **Misc:** Package updates | MP | [bb16adf0a41680c3482e57b44d4cc69969a780c4](https://github.com/admiralcloud/ac-api-express-extensions/commit/bb16adf0a41680c3482e57b44d4cc69969a780c4)    
Package updates  
Related issues: [browse/master#master](https://admiralcloud.atlassian.net/browse/master)
### Chores


* **Misc:** Updated packages | MP | [2efd7b68a7762a46706e3ac0b50ee5af90825738](https://github.com/admiralcloud/ac-api-express-extensions/commit/2efd7b68a7762a46706e3ac0b50ee5af90825738)    
Updated packages  
Related issues: [browse/master#master](https://admiralcloud.atlassian.net/browse/master)
## [1.1.47](https://github.com/admiralcloud/ac-api-express-extensions/compare/v1.1.46..v1.1.47) (2026-08-23 11:25:47)


### Bug Fix


* **App:** Package updates | MP | [0331b879ea4cc1ee624c59dfbaf230c49ca80916](https://github.com/admiralcloud/ac-api-express-extensions/commit/0331b879ea4cc1ee624c59dfbaf230c49ca80916)    
Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
## [1.1.46](https://github.com/admiralcloud/ac-api-express-extensions/compare/v1.1.45..v1.1.46) (2026-08-02 19:21:57)


### Bug Fix


* **apidocRoute:** Prefer active route over deprecated | MP | [c1374ecab9a569e1a60e523ceb1d8b83f2277b4b](https://github.com/admiralcloud/ac-api-express-extensions/commit/c1374ecab9a569e1a60e523ceb1d8b83f2277b4b)    
If we have an active route and a deprecated one for the same action, prefer the active one for APIdocs  
Related issues: [browse/master#master](https://admiralcloud.atlassian.net/browse/master)
### Chores


* **Misc:** Updated packages | MP | [dfd2ec6f641cd04c6256db9c9c83d7355b739197](https://github.com/admiralcloud/ac-api-express-extensions/commit/dfd2ec6f641cd04c6256db9c9c83d7355b739197)    
Updated packages  
Related issues: [browse/master#master](https://admiralcloud.atlassian.net/browse/master)
## [1.1.45](https://github.com/admiralcloud/ac-api-express-extensions/compare/v1.1.44..v1.1.45) (2026-08-01 14:02:16)


### Bug Fix


* **App:** Package updates | MP | [a65de3037b9ef37c141a4996558d5e6a8c3ee4dc](https://github.com/admiralcloud/ac-api-express-extensions/commit/a65de3037b9ef37c141a4996558d5e6a8c3ee4dc)    
Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
## [1.1.44](https://github.com/admiralcloud/ac-api-express-extensions/compare/v1.1.43..v1.1.44) (2026-07-12 07:44:09)


### Bug Fix


* **App:** Package updates | MP | [3bf2f3329e7223786ec19fae478490b9e5e924e2](https://github.com/admiralcloud/ac-api-express-extensions/commit/3bf2f3329e7223786ec19fae478490b9e5e924e2)    
Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
## [1.1.43](https://github.com/admiralcloud/ac-api-express-extensions/compare/v1.1.42..v1.1.43) (2026-06-22 15:08:38)


### Bug Fix


* **App:** Package updates | MP | [2630df42fe5c6a9a939c87e990ad3cef790b97e6](https://github.com/admiralcloud/ac-api-express-extensions/commit/2630df42fe5c6a9a939c87e990ad3cef790b97e6)    
Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
### Documentation


* **Misc:** Added info how to secure APIdoc | MP | [008c2936da99443b3948ec422283788ba5a4c11b](https://github.com/admiralcloud/ac-api-express-extensions/commit/008c2936da99443b3948ec422283788ba5a4c11b)    
Added info how to secure APIdoc with a policy on API level  
Related issues: [browse/master#master](https://admiralcloud.atlassian.net/browse/master)
## [1.1.42](https://github.com/admiralcloud/ac-api-express-extensions/compare/v1.1.41..v1.1.42) (2026-05-24 05:48:00)


### Bug Fix


* **App:** Package updates | MP | [784d516b613471a57de6936c0a3c004de7404df3](https://github.com/admiralcloud/ac-api-express-extensions/commit/784d516b613471a57de6936c0a3c004de7404df3)    
Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
## [1.1.41](https://github.com/admiralcloud/ac-api-express-extensions/compare/v1.1.40..v1.1.41) (2026-05-18 19:36:25)


### Bug Fix


* **App:** Package updates | MP | [90b2eb7b02ca7c6fbcd66d1c8b472f7560fc9785](https://github.com/admiralcloud/ac-api-express-extensions/commit/90b2eb7b02ca7c6fbcd66d1c8b472f7560fc9785)    
Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
## [1.1.40](https://github.com/admiralcloud/ac-api-express-extensions/compare/v1.1.39..v1.1.40) (2026-04-28 14:46:32)


### Bug Fix


* **sanitizer:** Process arrays in testmode | MP | [687b801cc59cfd0a3f08602c262152def4a8c74c](https://github.com/admiralcloud/ac-api-express-extensions/commit/687b801cc59cfd0a3f08602c262152def4a8c74c)    
Make sure arrays are also checked for NULL values  
Related issues: [browse/AC-8606#AC-8606](https://admiralcloud.atlassian.net/browse/AC-8606)
* **sanitizer:** Send IAM permission to sanitizer | MP | [01a6b928ed06628e0cf51e8b18ca4b56c313ef3b](https://github.com/admiralcloud/ac-api-express-extensions/commit/01a6b928ed06628e0cf51e8b18ca4b56c313ef3b)    
Send IAM permission to ac-sanitizer. Remove null values from response in testmode  
Related issues: [browse/AC-8606#AC-8606](https://admiralcloud.atlassian.net/browse/AC-8606)
### Tests


* **sanitizer:** Added test for IAM permissions | MP | [3b470480b40a5f9efd70c1b5630da915967ad1a9](https://github.com/admiralcloud/ac-api-express-extensions/commit/3b470480b40a5f9efd70c1b5630da915967ad1a9)    
Added test for IAM permissions  
Related issues: [browse/AC-8606#AC-8606](https://admiralcloud.atlassian.net/browse/AC-8606)
### Chores


* **Misc:** Updated packages | MP | [53fd79a43932bad3561888336edd391534c0d71a](https://github.com/admiralcloud/ac-api-express-extensions/commit/53fd79a43932bad3561888336edd391534c0d71a)    
Updated packages  
Related issues: [browse/AC-8606#AC-8606](https://admiralcloud.atlassian.net/browse/AC-8606)
## [1.1.39](https://github.com/admiralcloud/ac-api-express-extensions/compare/v1.1.38..v1.1.39) (2026-04-24 19:06:55)


### Bug Fix


* **App:** Package updates | MP | [841baf5e60e19d060b2a966ac23e497326202696](https://github.com/admiralcloud/ac-api-express-extensions/commit/841baf5e60e19d060b2a966ac23e497326202696)    
Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
## [1.1.38](https://github.com/admiralcloud/ac-api-express-extensions/compare/v1.1.37..v1.1.38) (2026-04-17 11:32:01)


### Bug Fix


* **apidocRoute:** Mnor adjustments to make sure we differentiate between actions | MP | [d7b909ee67bc1b97e3d15208f0e03b194201cb38](https://github.com/admiralcloud/ac-api-express-extensions/commit/d7b909ee67bc1b97e3d15208f0e03b194201cb38)    
Request and response actions must be handled separately  
Related issues: [browse/AC-8549#AC-8549](https://admiralcloud.atlassian.net/browse/AC-8549)
* **apidocRoute:** Allow IAMpermission for fields for single action | MP | [de228996e5e19e0a4de459f34573d486507100dc](https://github.com/admiralcloud/ac-api-express-extensions/commit/de228996e5e19e0a4de459f34573d486507100dc)    
It is possible to define IAM permissions for a field based on a single action in a multi-action definition  
Related issues: [browse/AC-8549#AC-8549](https://admiralcloud.atlassian.net/browse/AC-8549)
* **apidocRoute:** Minor fixes | MP | [d1f62719e375413be7095ecbfe0500b4f459c56c](https://github.com/admiralcloud/ac-api-express-extensions/commit/d1f62719e375413be7095ecbfe0500b4f459c56c)    
Minor fixes  
Related issues: [browse/AC-8549#AC-8549](https://admiralcloud.atlassian.net/browse/AC-8549)
* **apidocRoute:** Add field-level IAM permissions to API documentation | MP | [1fcc68c1e89e68173cba4b307b2a5b0c358ba552](https://github.com/admiralcloud/ac-api-express-extensions/commit/1fcc68c1e89e68173cba4b307b2a5b0c358ba552)    
Add field-level IAM permissions to API documentation  
Related issues: [browse/AC-8549#AC-8549](https://admiralcloud.atlassian.net/browse/AC-8549)
## [1.1.37](https://github.com/admiralcloud/ac-api-express-extensions/compare/v1.1.36..v1.1.37) (2026-04-17 07:50:51)


### Bug Fix


* **App:** Package updates | MP | [0813f44da80648ead676781119ec8b142c464b89](https://github.com/admiralcloud/ac-api-express-extensions/commit/0813f44da80648ead676781119ec8b142c464b89)    
Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
## [1.1.36](https://github.com/admiralcloud/ac-api-express-extensions/compare/v1.1.35..v1.1.36) (2026-04-04 11:14:18)


### Bug Fix


* **Misc:** Package updates | MP | [c79d7bd14fb0d1ae7a7167f54509336b7143ceb5](https://github.com/admiralcloud/ac-api-express-extensions/commit/c79d7bd14fb0d1ae7a7167f54509336b7143ceb5)    
Package updates  
Related issues: [browse/master#master](https://admiralcloud.atlassian.net/browse/master)
* **apidocRoute:** Honor disabling APIdoc on route | MP | [50d28a0f10af543052770664c848508a645adb96](https://github.com/admiralcloud/ac-api-express-extensions/commit/50d28a0f10af543052770664c848508a645adb96)    
Honor disabling APIdoc on route  
Related issues: [browse/AC-8508#AC-8508](https://admiralcloud.atlassian.net/browse/AC-8508)
### Chores


* **Misc:** Add Github action to run tests | MP | [6f4a9c856c4b8b42796f9c148d19f27589de1bd8](https://github.com/admiralcloud/ac-api-express-extensions/commit/6f4a9c856c4b8b42796f9c148d19f27589de1bd8)    
Add Github action to run tests

## [1.1.35](https://github.com/admiralcloud/ac-api-express-extensions/compare/v1.1.34..v1.1.35) (2026-04-01 15:45:57)


### Bug Fix

* **Misc:** Package update | MP | [134ab73fbf2203a692bcbe9edf3b43094927ce2a](https://github.com/admiralcloud/ac-api-express-extensions/commit/134ab73fbf2203a692bcbe9edf3b43094927ce2a)    
Package updates

## [1.1.34](https://github.com/admiralcloud/ac-api-express-extensions/compare/v1.1.33..v1.1.34) (2026-03-21 11:35:50)


### Bug Fix

* **Misc:** Fixed package.json | MP | [f58a08c12125454f3bc0b78623e53cd55f3578aa](https://github.com/admiralcloud/ac-api-express-extensions/commit/f58a08c12125454f3bc0b78623e53cd55f3578aa)    
Fixed package.json  
Related issues: [browse/master#master](https://admiralcloud.atlassian.net/browse/master)

## [1.1.33](https://github.com/admiralcloud/ac-api-express-extensions/compare/v1.1.32..v1.1.33) (2026-03-21 11:31:42)


### Bug Fix

* **Misc:** Package updates | MP | [0ce6d9a2709b2751d03d267a8a7d13ff8d1f139a](https://github.com/admiralcloud/ac-api-express-extensions/commit/0ce6d9a2709b2751d03d267a8a7d13ff8d1f139a)    
Package updates  
Related issues: [browse/master#master](https://admiralcloud.atlassian.net/browse/master)

## [1.1.32](https://github.com/admiralcloud/ac-api-express-extensions/compare/v1.1.31..v1.1.32) (2026-02-28 12:13:35)


### Bug Fix

* **Misc:** Package updates | MP | [0802c156564029b4ca8236bfb2800077233a6cf4](https://github.com/admiralcloud/ac-api-express-extensions/commit/0802c156564029b4ca8236bfb2800077233a6cf4)    
Package updates  
Related issues: [browse/master#master](https://admiralcloud.atlassian.net/browse/master)

## [1.1.31](https://github.com/admiralcloud/ac-api-express-extensions/compare/v1.1.30..v1.1.31) (2026-02-03 08:32:16)


### Bug Fix

* **Misc:** Package updates | MP | [72160dbd31dbc09635000cbf77c3e3dfb3e05daf](https://github.com/admiralcloud/ac-api-express-extensions/commit/72160dbd31dbc09635000cbf77c3e3dfb3e05daf)    
Package updates  
Related issues: [browse/master#master](https://admiralcloud.atlassian.net/browse/master)

## [1.1.30](https://github.com/admiralcloud/ac-api-express-extensions/compare/v1.1.29..v1.1.30) (2025-11-26 15:30:26)


### Bug Fix

* **Misc:** Package updates | MP | [669543e43c6ed4a7869d197a700e111c878ff440](https://github.com/admiralcloud/ac-api-express-extensions/commit/669543e43c6ed4a7869d197a700e111c878ff440)    
Package updates  
Related issues: [browse/master#master](https://admiralcloud.atlassian.net/browse/master)
* **Misc:** In testmode send release Lock | MP | [37bb1df3aa24f1c90e4a195fa3c404ae63ee28ac](https://github.com/admiralcloud/ac-api-express-extensions/commit/37bb1df3aa24f1c90e4a195fa3c404ae63ee28ac)    
Send res.emit for releaseLock  
Related issues: [browse/master#master](https://admiralcloud.atlassian.net/browse/master)

## [1.1.29](https://github.com/admiralcloud/ac-api-express-extensions/compare/v1.1.28..v1.1.29) (2025-10-27 19:11:59)


### Bug Fix

* **Misc:** Package updates | MP | [9559ce2fc3e8c6cf2f2155ebccc7035baaff62c5](https://github.com/admiralcloud/ac-api-express-extensions/commit/9559ce2fc3e8c6cf2f2155ebccc7035baaff62c5)    
Package updates  
Related issues: [browse/master#master](https://admiralcloud.atlassian.net/browse/master)

## [1.1.28](https://github.com/admiralcloud/ac-api-express-extensions/compare/v1.1.27..v1.1.28) (2025-09-21 13:47:04)


### Bug Fix

* **sanitizer:** Make sure checkPayload checks response payload | MP | [c4af6785f1c06a3e017258e765390232af891ca9](https://github.com/admiralcloud/ac-api-express-extensions/commit/c4af6785f1c06a3e017258e765390232af891ca9)    
If checkPayload is active, make sure to check response against APIdoc response definition  
Related issues: [browse/master#master](https://admiralcloud.atlassian.net/browse/master)

## [1.1.27](https://github.com/admiralcloud/ac-api-express-extensions/compare/v1.1.26..v1.1.27) (2025-09-20 18:07:31)


### Bug Fix

* **sanitizer:** optional field property must only be uesd in response | MP | [7eb98c83af9b95266907b7c2cd6c053b735b2fb2](https://github.com/admiralcloud/ac-api-express-extensions/commit/7eb98c83af9b95266907b7c2cd6c053b735b2fb2)    
optional field property must only be uesd in response  
Related issues: [browse/master#master](https://admiralcloud.atlassian.net/browse/master)

## [1.1.26](https://github.com/admiralcloud/ac-api-express-extensions/compare/v1.1.25..v1.1.26) (2025-09-20 14:11:11)


### Bug Fix

* **sanitizer:** Allow property optional for response payload definition | MP | [a35fc797ecec733b97c96617f9d43274dfdadecc](https://github.com/admiralcloud/ac-api-express-extensions/commit/a35fc797ecec733b97c96617f9d43274dfdadecc)    
Allow property optional for response payload definition  
Related issues: [browse/master#master](https://admiralcloud.atlassian.net/browse/master)

## [1.1.25](https://github.com/admiralcloud/ac-api-express-extensions/compare/v1.1.24..v1.1.25) (2025-09-20 14:08:07)


### Bug Fix

* **Misc:** Package updates | MP | [0ec0ee146daf96e121dd71b189294747e7cf167b](https://github.com/admiralcloud/ac-api-express-extensions/commit/0ec0ee146daf96e121dd71b189294747e7cf167b)    
Package updates  
Related issues: [browse/master#master](https://admiralcloud.atlassian.net/browse/master)

## [1.1.24](https://github.com/admiralcloud/ac-api-express-extensions/compare/v1.1.23..v1.1.24) (2025-09-19 05:14:14)


### Bug Fix

* **Misc:** Package updates | MP | [a709deb6367975cef1961223499a9f0b653a6fe1](https://github.com/admiralcloud/ac-api-express-extensions/commit/a709deb6367975cef1961223499a9f0b653a6fe1)    
Package updates  
Related issues: [browse/master#master](https://admiralcloud.atlassian.net/browse/master)

## [1.1.23](https://github.com/admiralcloud/ac-api-express-extensions/compare/v1.1.22..v1.1.23) (2025-09-10 13:17:10)


### Bug Fix

* **sanitizer:** Allow condition check with include | MP | [ab3628d86af7d3982b5ac3237ba9b541898ea02d](https://github.com/admiralcloud/ac-api-express-extensions/commit/ab3628d86af7d3982b5ac3237ba9b541898ea02d)    
Condition can have op=include and check that the parameter value is included in the given value  
Related issues: [browse/master#master](https://admiralcloud.atlassian.net/browse/master)
### Chores

* **Misc:** Updated packages | MP | [e5f1e8936b7c7a3413c9a945cdf63d32fed2a2ab](https://github.com/admiralcloud/ac-api-express-extensions/commit/e5f1e8936b7c7a3413c9a945cdf63d32fed2a2ab)    
Updated packages  
Related issues: [browse/master#master](https://admiralcloud.atlassian.net/browse/master)

## [1.1.22](https://github.com/admiralcloud/ac-api-express-extensions/compare/v1.1.21..v1.1.22) (2025-08-31 12:36:49)


### Bug Fix

* **Misc:** Package updates | MP | [bfc7032cfdd7be206b23dded9c84b5ab1066596b](https://github.com/admiralcloud/ac-api-express-extensions/commit/bfc7032cfdd7be206b23dded9c84b5ab1066596b)    
Package updates  
Related issues: [browse/master#master](https://admiralcloud.atlassian.net/browse/master)

## [1.1.21](https://github.com/admiralcloud/ac-api-express-extensions/compare/v1.1.20..v1.1.21) (2025-08-29 07:45:57)


### Bug Fix

* **apidocRoute:** Do not show verify function as property | MP | [da7791d13d1eac5d827cd8cff01fed46ec90a177](https://github.com/admiralcloud/ac-api-express-extensions/commit/da7791d13d1eac5d827cd8cff01fed46ec90a177)    
You can use verify function for schema to run functions in sanitizer (e.g. for mimetype checks). Make sure this function is not displayed as property in APIdoc  
Related issues: [browse/master#master](https://admiralcloud.atlassian.net/browse/master)

## [1.1.20](https://github.com/admiralcloud/ac-api-express-extensions/compare/v1.1.19..v1.1.20) (2025-08-13 08:48:31)


### Bug Fix

* **apidocRoute:** Improved APIdoc for response | MP | [429b8823db07d2a9e15c8d1400d81d2d8921fc94](https://github.com/admiralcloud/ac-api-express-extensions/commit/429b8823db07d2a9e15c8d1400d81d2d8921fc94)    
Response json for APIdoc now checks for a set name, then the action and then falls back to default response  
Related issues: [browse/master#master](https://admiralcloud.atlassian.net/browse/master)
### Chores

* **Misc:** Updated packages | MP | [76a705073a3b63fd9b32b2181115890a158e1d18](https://github.com/admiralcloud/ac-api-express-extensions/commit/76a705073a3b63fd9b32b2181115890a158e1d18)    
Updated packages  
Related issues: [browse/master#master](https://admiralcloud.atlassian.net/browse/master)

## [1.1.19](https://github.com/admiralcloud/ac-api-express-extensions/compare/v1.1.18..v1.1.19) (2025-05-19 06:12:59)


### Bug Fix

* **Misc:** Package updates | MP | [6af520a1f3b52d00e3951d78229a2dba5df918f9](https://github.com/admiralcloud/ac-api-express-extensions/commit/6af520a1f3b52d00e3951d78229a2dba5df918f9)    
Package updates  
Related issues: [browse/master#master](https://admiralcloud.atlassian.net/browse/master)

## [1.1.18](https://github.com/admiralcloud/ac-api-express-extensions/compare/v1.1.17..v1.1.18) (2025-05-15 05:45:50)


### Bug Fix

* **apidocRoute:** Prepare nested properties | MP | [cc87307442769cfe768d149e73b9982b63f1f126](https://github.com/admiralcloud/ac-api-express-extensions/commit/cc87307442769cfe768d149e73b9982b63f1f126)    
Make sure nested properties are also prepared for required, etc  
Related issues: [browse/master#master](https://admiralcloud.atlassian.net/browse/master)

## [1.1.17](https://github.com/admiralcloud/ac-api-express-extensions/compare/v1.1.16..v1.1.17) (2025-05-14 19:58:32)


### Bug Fix

* **apidocRoute:** Additonal parameters for APIdoc | MP | [89c76fb86c5868dcdf2aac9f996c488e4c53d956](https://github.com/admiralcloud/ac-api-express-extensions/commit/89c76fb86c5868dcdf2aac9f996c488e4c53d956)    
Additonal parameters for APIdoc  
Related issues: [browse/master#master](https://admiralcloud.atlassian.net/browse/master)

## [1.1.16](https://github.com/admiralcloud/ac-api-express-extensions/compare/v1.1.15..v1.1.16) (2025-05-14 19:40:38)


### Bug Fix

* **apidocRoute:** Added more properties for APIdoc | MP | [ded254e777a3e928288cf8576fb00ea2ac9f19e9](https://github.com/admiralcloud/ac-api-express-extensions/commit/ded254e777a3e928288cf8576fb00ea2ac9f19e9)    
Added more properties for APIdoc  
Related issues: [browse/master#master](https://admiralcloud.atlassian.net/browse/master)
### Chores

* **Misc:** Updated packages | MP | [95cc75ec3f6c075cc6762421e5b84737a8beb4e0](https://github.com/admiralcloud/ac-api-express-extensions/commit/95cc75ec3f6c075cc6762421e5b84737a8beb4e0)    
Updated packages  
Related issues: [browse/master#master](https://admiralcloud.atlassian.net/browse/master)

## [1.1.15](https://github.com/admiralcloud/ac-api-express-extensions/compare/v1.1.14..v1.1.15) (2025-05-07 12:50:18)


### Bug Fix

* **apidocRoute:** Add iamPermissions to APIdoc | MP | [6e085f8744c5a12c5335131e248d5884d0b30d7c](https://github.com/admiralcloud/ac-api-express-extensions/commit/6e085f8744c5a12c5335131e248d5884d0b30d7c)    
APIdoc now contains property iamPermissions per route  
Related issues: [browse/master#master](https://admiralcloud.atlassian.net/browse/master)

## [1.1.14](https://github.com/admiralcloud/ac-api-express-extensions/compare/v1.1.13..v1.1.14) (2025-05-06 18:09:07)


### Bug Fix

* **Misc:** Package updated | MP | [596718f8232d10251869df62b436c7d85065162b](https://github.com/admiralcloud/ac-api-express-extensions/commit/596718f8232d10251869df62b436c7d85065162b)    
Package updates  
Related issues: [browse/master#master](https://admiralcloud.atlassian.net/browse/master)

## [1.1.13](https://github.com/admiralcloud/ac-api-express-extensions/compare/v1.1.12..v1.1.13) (2025-04-20 06:19:54)


### Bug Fix

* **Misc:** Package updates | MP | [69b460670c9198b019440f80c98ffa4ad539968a](https://github.com/admiralcloud/ac-api-express-extensions/commit/69b460670c9198b019440f80c98ffa4ad539968a)    
Package updates  
Related issues: [browse/master#master](https://admiralcloud.atlassian.net/browse/master)

## [1.1.12](https://github.com/admiralcloud/ac-api-express-extensions/compare/v1.1.11..v1.1.12) (2025-04-02 08:47:39)


### Bug Fix

* **sanitizer:** Honor requirement in nested properties | MP | [7adb77bea86461df4fe274182fd448d9b37077b7](https://github.com/admiralcloud/ac-api-express-extensions/commit/7adb77bea86461df4fe274182fd448d9b37077b7)    
Honor method, actions, requirement in nested properties  
Related issues: [browse/master#master](https://admiralcloud.atlassian.net/browse/master)
### Chores

* **Misc:** Updated packages | MP | [42fe475ead515c2dfd931e2993f47c7a9274ee77](https://github.com/admiralcloud/ac-api-express-extensions/commit/42fe475ead515c2dfd931e2993f47c7a9274ee77)    
Updated packages  
Related issues: [browse/master#master](https://admiralcloud.atlassian.net/browse/master)

## [1.1.11](https://github.com/admiralcloud/ac-api-express-extensions/compare/v1.1.10..v1.1.11) (2025-01-25 13:18:38)


### Bug Fix

* **Misc:** Updated packages | MP | [9c8ad73b9e791023230c77c4702dc19e727fcb7c](https://github.com/admiralcloud/ac-api-express-extensions/commit/9c8ad73b9e791023230c77c4702dc19e727fcb7c)    
Updated packages  
Related issues: [browse/master#master](https://admiralcloud.atlassian.net/browse/master)

## [1.1.10](https://github.com/admiralcloud/ac-api-express-extensions/compare/v1.1.9..v1.1.10) (2025-01-25 10:02:11)


### Bug Fix

* **Misc:** Package updates | MP | [07e66ef4c5f1e986b39746d23c84f42d7a89e2b3](https://github.com/admiralcloud/ac-api-express-extensions/commit/07e66ef4c5f1e986b39746d23c84f42d7a89e2b3)    
Package updates  
Related issues: [browse/master#master](https://admiralcloud.atlassian.net/browse/master)
<a name="1.1.9"></a>

## [1.1.9](https://github.com/admiralcloud/ac-api-express-extensions/compare/v1.1.8..v1.1.9) (2024-09-20 12:36:52)


### Bug Fix

* **Misc:** Package updates | MP | [262320409bac25ff1ffb74c04c764841b31c0a14](https://github.com/admiralcloud/ac-api-express-extensions/commit/262320409bac25ff1ffb74c04c764841b31c0a14)    
Package updates  
Related issues: [browse/master#master](https://admiralcloud.atlassian.net/browse/master)
<a name="1.1.8"></a>

## [1.1.8](https://github.com/admiralcloud/ac-api-express-extensions/compare/v1.1.7..v1.1.8) (2024-07-06 19:13:23)


### Bug Fix

* **Misc:** Package updates | MP | [f037d4f919c26cfe285e86760e929935252bc45b](https://github.com/admiralcloud/ac-api-express-extensions/commit/f037d4f919c26cfe285e86760e929935252bc45b)    
Package updates  
Related issues: [browse/master#master](https://admiralcloud.atlassian.net/browse/master)
<a name="1.1.7"></a>

## [1.1.7](https://github.com/admiralcloud/ac-api-express-extensions/compare/v1.1.6..v1.1.7) (2024-07-06 18:55:33)


### Bug Fix

* **Misc:** Package updates | MP | [350a8d11fb59cc7ec9b4315bf182f5c78c2721d5](https://github.com/admiralcloud/ac-api-express-extensions/commit/350a8d11fb59cc7ec9b4315bf182f5c78c2721d5)    
Package updates  
Related issues: [browse/master#master](https://admiralcloud.atlassian.net/browse/master)
<a name="1.1.6"></a>

## [1.1.6](https://github.com/admiralcloud/ac-api-express-extensions/compare/v1.1.5..v1.1.6) (2024-07-06 13:12:59)


### Bug Fix

* **Misc:** Package upates | MP | [cfbfc67ca3144e340b464bad63fbbb5e26a6ab4d](https://github.com/admiralcloud/ac-api-express-extensions/commit/cfbfc67ca3144e340b464bad63fbbb5e26a6ab4d)    
Package updates  
Related issues: [browse/master#master](https://admiralcloud.atlassian.net/browse/master)
<a name="1.1.5"></a>

## [1.1.5](https://github.com/admiralcloud/ac-api-express-extensions/compare/v1.1.4..v1.1.5) (2024-06-11 10:49:16)


### Bug Fix

* **sanitizer:** Package update | MP | [51a4b691c5605f6491397769851f339cdc4ffc5f](https://github.com/admiralcloud/ac-api-express-extensions/commit/51a4b691c5605f6491397769851f339cdc4ffc5f)    
Package update  
Related issues: [browse/master#master](https://admiralcloud.atlassian.net/browse/master)
<a name="1.1.4"></a>

## [1.1.4](https://github.com/admiralcloud/ac-api-express-extensions/compare/v1.1.3..v1.1.4) (2024-06-05 14:36:38)


### Bug Fix

* **Misc:** Package updates | MP | [2e7e7af9d27e82d1626c1a1f476c6b85e64622dd](https://github.com/admiralcloud/ac-api-express-extensions/commit/2e7e7af9d27e82d1626c1a1f476c6b85e64622dd)    
Package updates  
Related issues: [browse/master#master](https://admiralcloud.atlassian.net/browse/master)
<a name="1.1.3"></a>

## [1.1.3](https://github.com/admiralcloud/ac-api-express-extensions/compare/v1.1.2..v1.1.3) (2024-02-26 07:43:19)


### Bug Fix

* **Misc:** Package updates | MP | [6d62cf0ae2a26ea9cb907d860dd97e57254a7b28](https://github.com/admiralcloud/ac-api-express-extensions/commit/6d62cf0ae2a26ea9cb907d860dd97e57254a7b28)    
Package updates  
Related issues: [browse/master#master](https://admiralcloud.atlassian.net/browse/master)
<a name="1.1.2"></a>

## [1.1.2](https://github.com/admiralcloud/ac-api-express-extensions/compare/v1.1.1..v1.1.2) (2024-01-27 18:22:47)


### Bug Fix

* **Misc:** Package updates | MP | [a46da29a2892ac69d5a964d006574df061215dc4](https://github.com/admiralcloud/ac-api-express-extensions/commit/a46da29a2892ac69d5a964d006574df061215dc4)    
Package updates  
Related issues: [browse/master#master](https://admiralcloud.atlassian.net/browse/master)
<a name="1.1.1"></a>

## [1.1.1](https://github.com/admiralcloud/ac-api-express-extensions/compare/v1.1.0..v1.1.1) (2023-12-10 14:39:13)


### Bug Fix

* **Misc:** Package update | MP | [d2524ace19b69ec296b2bfc81b8b3e22b0cf8807](https://github.com/admiralcloud/ac-api-express-extensions/commit/d2524ace19b69ec296b2bfc81b8b3e22b0cf8807)    
ac-sanitizer 4.0.5  
Related issues: [browse/master#master](https://admiralcloud.atlassian.net/browse/master)
<a name="1.1.0"></a>
 
# [1.1.0](https://github.com/admiralcloud/ac-api-express-extensions/compare/v1.0.6..v1.1.0) (2023-11-09 09:27:30)


### Feature

* **sanitizer:** multi-condition support for field requirement | VD | [7f97332a229ca8a4d3d110c96e9d626b062bdfe0](https://github.com/admiralcloud/ac-api-express-extensions/commit/7f97332a229ca8a4d3d110c96e9d626b062bdfe0)    
multi-condition support for field requirement  
Related issues: [browse/AC-5058#AC-5058](https://admiralcloud.atlassian.net/browse/AC-5058)
### Chores

* **Misc:** Updated packages | VD | [0e09ce0e4fd9feaab89efb2997dc1e051346b60c](https://github.com/admiralcloud/ac-api-express-extensions/commit/0e09ce0e4fd9feaab89efb2997dc1e051346b60c)    
Updated packages
<a name="1.0.6"></a>

## [1.0.6](https://github.com/admiralcloud/ac-api-express-extensions/compare/v1.0.5..v1.0.6) (2023-09-29 09:29:09)


### Bug Fix

* **Misc:** Package updates | MP | [6d6f9b57277764a44e65408be666034809bec90a](https://github.com/admiralcloud/ac-api-express-extensions/commit/6d6f9b57277764a44e65408be666034809bec90a)    
Package updates  
Related issues: [browse/master#master](https://admiralcloud.atlassian.net/browse/master)
<a name="1.0.5"></a>

## [1.0.5](https://github.com/admiralcloud/ac-api-express-extensions/compare/v1.0.4..v1.0.5) (2023-07-21 19:19:16)


### Bug Fix

* **Misc:** Package updates | MP | [9c079cc6926524664eb7d2d9ca1c79927e2b2a41](https://github.com/admiralcloud/ac-api-express-extensions/commit/9c079cc6926524664eb7d2d9ca1c79927e2b2a41)    
Package update  
Related issues: [/issues#undefined](https://github.com//issues/undefined)
<a name="1.0.4"></a>

## [1.0.4](https://github.com/admiralcloud/ac-api-express-extensions/compare/v1.0.3..v1.0.4) (2023-06-18 11:42:36)


### Bug Fix

* **sanitizer:** Updated sanitizer to version 4.0.2 | MP | [a91ee2fc1f16b9fb0350014b2595407738ce31d4](https://github.com/admiralcloud/ac-api-express-extensions/commit/a91ee2fc1f16b9fb0350014b2595407738ce31d4)    
Updated sanitizer to version 4.0.2  
Related issues: [browse/master#master](https://admiralcloud.atlassian.net/browse/master)
<a name="1.0.3"></a>

## [1.0.3](https://github.com/admiralcloud/ac-api-express-extensions/compare/v1.0.2..v1.0.3) (2023-05-29 07:25:29)


### Bug Fix

* **sanitizer:** Allow ignoreUnknownFields | MP | [1981a3b20787ec583b50ac7d294da513c0fbab73](https://github.com/admiralcloud/ac-api-express-extensions/commit/1981a3b20787ec583b50ac7d294da513c0fbab73)    
Allow ignoreUnknownFields on per-route basis  
Related issues: [browse/AC-4381#AC-4381](https://admiralcloud.atlassian.net/browse/AC-4381)
<a name="1.0.2"></a>

## [1.0.2](https://github.com/admiralcloud/ac-api-express-extensions/compare/v1.0.1..v1.0.2) (2023-04-18 18:46:19)


### Bug Fix

* **sanitizer:** Updated ac-sanitizer | MP | [7d8587b676f2e76d57d6c7204e9020cca761fe29](https://github.com/admiralcloud/ac-api-express-extensions/commit/7d8587b676f2e76d57d6c7204e9020cca761fe29)    
Sanitizer 4.0.1 provides a fix for sanitizing arrays of objects  
Related issues: [browse/master#master](https://admiralcloud.atlassian.net/browse/master)
<a name="1.0.1"></a>

## [1.0.1](https://github.com/admiralcloud/ac-api-express-extensions/compare/v1.0.0..v1.0.1) (2023-04-18 15:39:17)


### Bug Fix

* **sanitizer:** Honor adminLevel and omitFields when sanitizing | MP | [e1527fa9b33d9ab9eac1a07ee0e86695f7bd5ad7](https://github.com/admiralcloud/ac-api-express-extensions/commit/e1527fa9b33d9ab9eac1a07ee0e86695f7bd5ad7)    
Use adminLevel on field level and omitFields setting  
Related issues: [browse/master#master](https://admiralcloud.atlassian.net/browse/master)
### Chores

* **Misc:** Updated packages | MP | [1ed00e5256e18a8c5f8ca706c2bc78d71ee783e2](https://github.com/admiralcloud/ac-api-express-extensions/commit/1ed00e5256e18a8c5f8ca706c2bc78d71ee783e2)    
Updated packages  
Related issues: [browse/master#master](https://admiralcloud.atlassian.net/browse/master)
<a name="1.0.0"></a>
 
# [1.0.0](https://github.com/admiralcloud/ac-api-express-extensions/compare/v0.2.42..v1.0.0) (2023-03-30 16:08:37)


### Bug Fix

* **Misc:** Package updates | MP | [f40a31fb1f9ca6ae45e267f0fb63cf129c147e08](https://github.com/admiralcloud/ac-api-express-extensions/commit/f40a31fb1f9ca6ae45e267f0fb63cf129c147e08)    
Package updates  
Related issues: [browse/master#master](https://admiralcloud.atlassian.net/browse/master)
## BREAKING CHANGES
* **Misc:** Node 16 is required
<a name="0.2.42"></a>

## [0.2.42](https://github.com/admiralcloud/ac-api-express-extensions/compare/v0.2.41..v0.2.42) (2023-01-28 19:38:39)


### Bug Fix

* **Misc:** Package updates | MP | [40754b442031a53791a61a2cf1384690f87f8177](https://github.com/admiralcloud/ac-api-express-extensions/commit/40754b442031a53791a61a2cf1384690f87f8177)    
Package updates  
Related issues: [browse/master#master](https://admiralcloud.atlassian.net/browse/master)
<a name="0.2.41"></a>

## [0.2.41](https://github.com/admiralcloud/ac-api-express-extensions/compare/v0.2.40..v0.2.41) (2023-01-28 19:04:14)


### Bug Fix

* **Misc:** Package updates | MP | [e4ae91e5a93d56245fe38f0f5d10bedbde3d4888](https://github.com/admiralcloud/ac-api-express-extensions/commit/e4ae91e5a93d56245fe38f0f5d10bedbde3d4888)    
Package updates  
Related issues: [browse/master#master](https://admiralcloud.atlassian.net/browse/master)
<a name="0.2.40"></a>

## [0.2.40](https://github.com/admiralcloud/ac-api-express-extensions/compare/v0.2.39..v0.2.40) (2022-09-15 10:40:26)


### Bug Fix

* **apidocRoute:** Add more flexibility for response object in APIdocs | MP | [937a15eba4e244e7596d93c20c7146bf7626772f](https://github.com/admiralcloud/ac-api-express-extensions/commit/937a15eba4e244e7596d93c20c7146bf7626772f)    
Currently only response or response.ACTION was posssible as actions in APIdoc. Now you can use other response actions like response.singleTag and use them by adding query parameter responseName=singleTag to your APIdoc query  
Related issues: [/issues#undefined](https://github.com//issues/undefined)
### Chores

* **Misc:** Updated packages | MP | [90e026eff340651087213034832a50b90114b8ab](https://github.com/admiralcloud/ac-api-express-extensions/commit/90e026eff340651087213034832a50b90114b8ab)    
Updated packages  
Related issues: [browse/master#master](https://admiralcloud.atlassian.net/browse/master)
<a name="0.2.39"></a>

## [0.2.39](https://github.com/admiralcloud/ac-api-express-extensions/compare/v0.2.38..v0.2.39) (2022-07-23 06:56:08)


### Bug Fix

* **Misc:** Package updates | MP | [35739da733c2ed3de33817e45226eb7059c7eca2](https://github.com/admiralcloud/ac-api-express-extensions/commit/35739da733c2ed3de33817e45226eb7059c7eca2)    
Package updates  
Related issues: [/issues#undefined](https://github.com//issues/undefined)
<a name="0.2.38"></a>

## [0.2.38](https://github.com/admiralcloud/ac-api-express-extensions/compare/v0.2.37..v0.2.38) (2022-06-25 09:03:40)


### Bug Fix

* **Misc:** Package updates | MP | [12cac58b88d203958310a45ec9e6cbcc647fd129](https://github.com/admiralcloud/ac-api-express-extensions/commit/12cac58b88d203958310a45ec9e6cbcc647fd129)    
Package updates  
Related issues: [/issues#undefined](https://github.com//issues/undefined)
<a name="0.2.37"></a>

## [0.2.37](https://github.com/admiralcloud/ac-api-express-extensions/compare/v0.2.36..v0.2.37) (2022-05-15 19:28:36)


### Bug Fix

* **Misc:** Package updates | MP | [db6aae6dfbb047b307b6e1ed8f43a7bc475482d6](https://github.com/admiralcloud/ac-api-express-extensions/commit/db6aae6dfbb047b307b6e1ed8f43a7bc475482d6)    
Package updates  
Related issues: [/issues#undefined](https://github.com//issues/undefined)
<a name="0.2.36"></a>

## [0.2.36](https://github.com/admiralcloud/ac-api-express-extensions/compare/v0.2.35..v0.2.36) (2022-04-28 11:22:06)


### Bug Fix

* **sanitizer:** Update package | MP | [cd580e90dcb7eba5705b0ccdf391a9898f764e78](https://github.com/admiralcloud/ac-api-express-extensions/commit/cd580e90dcb7eba5705b0ccdf391a9898f764e78)    
Updated ac-sanitizer  
Related issues: [/issues#undefined](https://github.com//issues/undefined)
<a name="0.2.35"></a>

## [0.2.35](https://github.com/admiralcloud/ac-api-express-extensions/compare/v0.2.34..v0.2.35) (2022-04-25 13:04:55)


### Bug Fix

* **sanitizer:** Typo fix | MP | [f9c576a9652352eb45515e3b59e81bf45b348176](https://github.com/admiralcloud/ac-api-express-extensions/commit/f9c576a9652352eb45515e3b59e81bf45b348176)    
Typo fix  
Related issues: [/issues#undefined](https://github.com//issues/undefined)
<a name="0.2.34"></a>

## [0.2.34](https://github.com/admiralcloud/ac-api-express-extensions/compare/v0.2.33..v0.2.34) (2022-04-24 19:39:41)


### Bug Fix

* **sanitizer:** Updated ac-sanitizer | MP | [39ee9fe48bd53bccf122d3992f5dbdf534c9d929](https://github.com/admiralcloud/ac-api-express-extensions/commit/39ee9fe48bd53bccf122d3992f5dbdf534c9d929)    
Updated ac-sanitizer  
Related issues: [/issues#undefined](https://github.com//issues/undefined)
### Style

* **Misc:** Formatted file | MP | [cecb6063ff3f14de414175af718e6e89b9595fe7](https://github.com/admiralcloud/ac-api-express-extensions/commit/cecb6063ff3f14de414175af718e6e89b9595fe7)    
Formatted file  
Related issues: [/issues#undefined](https://github.com//issues/undefined)
<a name="0.2.33"></a>

## [0.2.33](https://github.com/admiralcloud/ac-api-express-extensions/compare/v0.2.32..v0.2.33) (2022-04-24 18:45:53)


### Bug Fix

* **sanitizer:** Updated ac-sanitizer | MP | [955c5bc4bd47de0ce0cb1a87881330565f23deb5](https://github.com/admiralcloud/ac-api-express-extensions/commit/955c5bc4bd47de0ce0cb1a87881330565f23deb5)    
Updated ac-sanitizer  
Related issues: [/issues#undefined](https://github.com//issues/undefined)
<a name="0.2.32"></a>

## [0.2.32](https://github.com/admiralcloud/ac-api-express-extensions/compare/v0.2.31..v0.2.32) (2022-04-24 18:10:57)


### Bug Fix

* **Misc:** Updated ac-sanitizer | MP | [eb07d8884b6c4f8115c3b2847377bd9046d029a6](https://github.com/admiralcloud/ac-api-express-extensions/commit/eb07d8884b6c4f8115c3b2847377bd9046d029a6)    
Updated ac-sanitizer  
Related issues: [/issues#undefined](https://github.com//issues/undefined)
<a name="0.2.31"></a>

## [0.2.31](https://github.com/admiralcloud/ac-api-express-extensions/compare/v0.2.30..v0.2.31) (2022-04-24 14:58:46)


### Bug Fix

* **Misc:** Package update | MP | [f9ddfafa75984188c8f573771ee5d0589541988c](https://github.com/admiralcloud/ac-api-express-extensions/commit/f9ddfafa75984188c8f573771ee5d0589541988c)    
Package update  
Related issues: [browse/master#master](https://admiralcloud.atlassian.net/browse/master)
<a name="0.2.30"></a>

## [0.2.30](https://github.com/admiralcloud/ac-api-express-extensions/compare/v0.2.29..v0.2.30) (2022-04-24 14:24:47)


### Bug Fix

* **Misc:** Updated ac-sanitizer | MP | [6aa77a236ac3588388c268bf67a45dd48973c64f](https://github.com/admiralcloud/ac-api-express-extensions/commit/6aa77a236ac3588388c268bf67a45dd48973c64f)    
Update package to allow empty string for integer  
string  
Related issues: [/issues#undefined](https://github.com//issues/undefined)
<a name="0.2.29"></a>

## [0.2.29](https://github.com/admiralcloud/ac-api-express-extensions/compare/v0.2.28..v0.2.29) (2022-04-24 08:06:49)


### Bug Fix

* **sanitizer:** Clone fields before sanitizing | MP | [3037fe1390d06cce8c2b2bd0cddec20af3ae7126](https://github.com/admiralcloud/ac-api-express-extensions/commit/3037fe1390d06cce8c2b2bd0cddec20af3ae7126)    
Without cloning fields might be removed by filtering for actions.  
Related issues: [/issues#undefined](https://github.com//issues/undefined)
### Chores

* **Misc:** Updated packages | MP | [6df60323cb06d17be9ebe7d4de24b6036b492bd4](https://github.com/admiralcloud/ac-api-express-extensions/commit/6df60323cb06d17be9ebe7d4de24b6036b492bd4)    
Updated packages  
Related issues: [browse/master#master](https://admiralcloud.atlassian.net/browse/master)
<a name="0.2.28"></a>

## [0.2.28](https://github.com/admiralcloud/ac-api-express-extensions/compare/v0.2.27..v0.2.28) (2022-04-23 17:13:59)


### Bug Fix

* **sanitizer:** Typo fix | MP | [813937a7885beb15f90ae8c3310f9fb28b558959](https://github.com/admiralcloud/ac-api-express-extensions/commit/813937a7885beb15f90ae8c3310f9fb28b558959)    
Clone at proper position  
Related issues: [Clone fields for fieldDefinition function/issues#undefined](https://github.com/Clone fields for fieldDefinition function/issues/undefined)
* **sanitizer:** Honor actions for properties | MP | [a98360c345de6c1fb0cc4532263ac519e6d8afa1](https://github.com/admiralcloud/ac-api-express-extensions/commit/a98360c345de6c1fb0cc4532263ac519e6d8afa1)    
If actions are set for properties, use them too.  
Related issues: [/issues#undefined](https://github.com//issues/undefined)
<a name="0.2.27"></a>

## [0.2.27](https://github.com/admiralcloud/ac-api-express-extensions/compare/v0.2.26..v0.2.27) (2022-04-22 17:01:53)


### Bug Fix

* **Misc:** New function to fetch field definition for a given field, controller and action | MP | [c16e1e6d77ffdb9254120ad31d9d7d20f51d10fb](https://github.com/admiralcloud/ac-api-express-extensions/commit/c16e1e6d77ffdb9254120ad31d9d7d20f51d10fb)    
New function to fetch field definition for a given field, controller and action  
Related issues: [/issues#undefined](https://github.com//issues/undefined)
<a name="0.2.26"></a>

## [0.2.26](https://github.com/admiralcloud/ac-api-express-extensions/compare/v0.2.25..v0.2.26) (2022-04-22 16:55:36)


### Bug Fix

* **allParams:** Allow default value of 0 | MP | [e501dfa78e02e2bb2f2010501fc8dad53023bdcf](https://github.com/admiralcloud/ac-api-express-extensions/commit/e501dfa78e02e2bb2f2010501fc8dad53023bdcf)    
Allow default value of 0  
Related issues: [browse/master#master](https://admiralcloud.atlassian.net/browse/master)
### Chores

* **Misc:** Updated packages | MP | [a3e8e7a6b0bfac4d0a09ec65d458216d9502727d](https://github.com/admiralcloud/ac-api-express-extensions/commit/a3e8e7a6b0bfac4d0a09ec65d458216d9502727d)    
Updated packages  
Related issues: [browse/master#master](https://admiralcloud.atlassian.net/browse/master)
<a name="0.2.25"></a>

## [0.2.25](https://github.com/admiralcloud/ac-api-express-extensions/compare/v0.2.24..v0.2.25) (2022-04-20 19:08:09)


### Bug Fix

* **Misc:** Fixed using chai expect | MP | [29dacc8636cc13775f8d01713e6fd07453ccc7be](https://github.com/admiralcloud/ac-api-express-extensions/commit/29dacc8636cc13775f8d01713e6fd07453ccc7be)    
Fixed using chai expect  
Related issues: [browse/master#master](https://admiralcloud.atlassian.net/browse/master)
* **Misc:** New field parameters | MP | [2e36052c7359862ab6a0f579c97ab18b2a90f39c](https://github.com/admiralcloud/ac-api-express-extensions/commit/2e36052c7359862ab6a0f579c97ab18b2a90f39c)    
Do not add fields to APIdoc by setting property noDocumentation to true. Use property enumFor as array of objecs - similar to requiredFor - to have fine-grained control of enum on per-action base.  
Related issues: [browse/master#master](https://admiralcloud.atlassian.net/browse/master)
<a name="0.2.24"></a>

## [0.2.24](https://github.com/admiralcloud/ac-api-express-extensions/compare/v0.2.23..v0.2.24) (2022-04-20 11:42:27)


### Bug Fix

* **Misc:** Packages updates | MP | [134add0c091df5dbd5429a865925f92396925f84](https://github.com/admiralcloud/ac-api-express-extensions/commit/134add0c091df5dbd5429a865925f92396925f84)    
Packages updated  
Related issues: [browse/master#master](https://admiralcloud.atlassian.net/browse/master)
<a name="0.2.23"></a>

## [0.2.23](https://github.com/admiralcloud/ac-api-express-extensions/compare/v0.2.22..v0.2.23) (2021-11-28 08:10:32)


### Bug Fix

* **sanitizer:** Add option checkPayload for testmode | MP | [f5ce81e6cdee73d4a8c5cc7f25e7d5d5c12481af](https://github.com/admiralcloud/ac-api-express-extensions/commit/f5ce81e6cdee73d4a8c5cc7f25e7d5d5c12481af)    
In testmode you can use payload parameter checkPayload to only check the payload (helpful for tests)  
Related issues: [admiralcloud/ac-api-express-extensions#1](https://github.com/admiralcloud/ac-api-express-extensions/issues/1) [mmpro/ac-api-server#340](https://github.com/mmpro/ac-api-server/issues/340)
<a name="0.2.22"></a>

## [0.2.22](https://github.com/admiralcloud/ac-api-express-extensions/compare/v0.2.21..v0.2.22) (2021-11-27 15:04:58)


### Bug Fix

* **Misc:** Function mapFieldDefinition is now public | MP | [14e3af8fd5f25b9bae0535877a0f2cd029aebe5a](https://github.com/admiralcloud/ac-api-express-extensions/commit/14e3af8fd5f25b9bae0535877a0f2cd029aebe5a)    
Function mapFieldDefinition is now public
* **Misc:** Package updates | MP | [335e57be7d154846d33c175d670afaa7b604a0a1](https://github.com/admiralcloud/ac-api-express-extensions/commit/335e57be7d154846d33c175d670afaa7b604a0a1)    
Package updates
<a name="0.2.21"></a>

## [0.2.21](https://github.com/admiralcloud/ac-api-express-extensions/compare/v0.2.20..v0.2.21) (2021-10-09 17:33:51)


### Bug Fix

* **Misc:** Package updates | MP | [167f98beb78c9f750cddb4ddc1d553b98ff0ae9a](https://github.com/admiralcloud/ac-api-express-extensions/commit/167f98beb78c9f750cddb4ddc1d553b98ff0ae9a)    
Package updates
<a name="0.2.20"></a>

## [0.2.20](https://github.com/admiralcloud/ac-api-express-extensions/compare/v0.2.19..v0.2.20) (2021-10-09 11:24:08)


### Bug Fix

* **Misc:** Package updates | MP | [fdd7e61332497fff19543897fd73ca464c02c91a](https://github.com/admiralcloud/ac-api-express-extensions/commit/fdd7e61332497fff19543897fd73ca464c02c91a)    
Package updates
### Chores

* **Misc:** Update acsemver | MP | [07e426ef972241f47abab200feb82450f9fdb670](https://github.com/admiralcloud/ac-api-express-extensions/commit/07e426ef972241f47abab200feb82450f9fdb670)    
Udpate acsemver
<a name="0.2.19"></a>

## [0.2.19](https://github.com/mmpro/ac-api-express-extensions/compare/v0.2.18..v0.2.19) (2021-06-18 10:53:58)


### Bug Fix

* **sanitizer:** Package update | MP | [79121f91e6d2011788606c4d91297a2d2c18ec15](https://github.com/mmpro/ac-api-express-extensions/commit/79121f91e6d2011788606c4d91297a2d2c18ec15)    
Package update
<a name="0.2.18"></a>

## [0.2.18](https://github.com/mmpro/ac-api-express-extensions/compare/v0.2.17..v0.2.18) (2021-06-18 07:23:31)


### Bug Fix

* **Misc:** Package updates | MP | [8dbd986bf0f41b4ba9544af0c85f51c9b4945695](https://github.com/mmpro/ac-api-express-extensions/commit/8dbd986bf0f41b4ba9544af0c85f51c9b4945695)    
Package updates
<a name="0.2.17"></a>

## [0.2.17](https://github.com/mmpro/ac-api-express-extensions/compare/v0.2.16..v0.2.17) (2021-05-11 07:17:03)


### Bug Fix

* **sanitizer:** Updated ac-sanitizer | MP | [a039cc65d6abd8a2caf4d82231a13d4803c23662](https://github.com/mmpro/ac-api-express-extensions/commit/a039cc65d6abd8a2caf4d82231a13d4803c23662)    
Updated ac-sanitizer
<a name="0.2.16"></a>

## [0.2.16](https://github.com/mmpro/ac-api-express-extensions/compare/v0.2.15..v0.2.16) (2021-05-11 04:26:57)


### Bug Fix

* **sanitizer:** Updated ac-sanitizer | MP | [3e9507d33dfdd81d67a7ffd97eb95b529617bb0f](https://github.com/mmpro/ac-api-express-extensions/commit/3e9507d33dfdd81d67a7ffd97eb95b529617bb0f)    
Updated ac-sanitizer
<a name="0.2.15"></a>

## [0.2.15](https://github.com/mmpro/ac-api-express-extensions/compare/v0.2.14..v0.2.15) (2021-05-06 17:03:08)


### Bug Fix

* **sanitizer:** Minor fix for required, if required is a field path | MP | [8359ff84386f80710488975454a8462dd7e17806](https://github.com/mmpro/ac-api-express-extensions/commit/8359ff84386f80710488975454a8462dd7e17806)    
Do not use value but field path
### Chores

* **Misc:** Updated packages | MP | [e49a9e69091789c299eb05d9c3c4dc846cfea12f](https://github.com/mmpro/ac-api-express-extensions/commit/e49a9e69091789c299eb05d9c3c4dc846cfea12f)    
Updated packages
<a name="0.2.14"></a>

## [0.2.14](https://github.com/mmpro/ac-api-express-extensions/compare/v0.2.13..v0.2.14) (2021-05-05 14:29:17)


### Bug Fix

* **sanitizer:** Updated ac-sanitizer | MP | [9efc85807e81c3179cd4795ac2dfc23b57d3a6a1](https://github.com/mmpro/ac-api-express-extensions/commit/9efc85807e81c3179cd4795ac2dfc23b57d3a6a1)    
Updated ac-sanitizer
<a name="0.2.13"></a>

## [0.2.13](https://github.com/mmpro/ac-api-express-extensions/compare/v0.2.12..v0.2.13) (2021-05-05 09:54:58)


### Bug Fix

* **sanitizer:** Updated ac-sanitizer | MP | [631dd87a7c255c7bf13d3916e331bdecb3fb7e46](https://github.com/mmpro/ac-api-express-extensions/commit/631dd87a7c255c7bf13d3916e331bdecb3fb7e46)    
Updated ac-sanitizer
<a name="0.2.12"></a>

## [0.2.12](https://github.com/mmpro/ac-api-express-extensions/compare/v0.2.11..v0.2.12) (2021-05-05 08:57:40)


### Bug Fix

* **sanitizer:** Updated ac-sanitizer | MP | [e046877b8ea8d7602532a455ecbac997ce9fd9c9](https://github.com/mmpro/ac-api-express-extensions/commit/e046877b8ea8d7602532a455ecbac997ce9fd9c9)    
Updated ac-sanitizer
<a name="0.2.11"></a>

## [0.2.11](https://github.com/mmpro/ac-api-express-extensions/compare/v0.2.10..v0.2.11) (2021-05-02 10:55:49)


### Bug Fix

* **Misc:** Package updates | MP | [1bb100bee41e4d626bf1fb8eedcdcc6020164376](https://github.com/mmpro/ac-api-express-extensions/commit/1bb100bee41e4d626bf1fb8eedcdcc6020164376)    
Package updates
<a name="0.2.10"></a>

## [0.2.10](https://github.com/mmpro/ac-api-express-extensions/compare/v0.2.9..v0.2.10) (2021-05-02 08:56:18)


### Bug Fix

* **Misc:** Package updates | MP | [b6dd5aa8350da2352e3b78ba76ccc17ba5feae79](https://github.com/mmpro/ac-api-express-extensions/commit/b6dd5aa8350da2352e3b78ba76ccc17ba5feae79)    
Mainly ac-sanitizer
<a name="0.2.9"></a>

## [0.2.9](https://github.com/mmpro/ac-api-express-extensions/compare/v0.2.8..v0.2.9) (2021-04-13 15:43:00)


### Bug Fix

* **Misc:** Updated packages | MP | [ef1297021d2cb3bd59331c15b1308a2664395c99](https://github.com/mmpro/ac-api-express-extensions/commit/ef1297021d2cb3bd59331c15b1308a2664395c99)    
Updated packages
<a name="0.2.8"></a>

## [0.2.8](https://github.com/mmpro/ac-api-express-extensions/compare/v0.2.7..v0.2.8) (2021-03-26 06:54:20)


### Bug Fix

* **Misc:** Package updates | MP | [6d7061fa5c4c93ff6248606a4d105aafa8fe4bc0](https://github.com/mmpro/ac-api-express-extensions/commit/6d7061fa5c4c93ff6248606a4d105aafa8fe4bc0)    
Package updates
<a name="0.2.7"></a>

## [0.2.7](https://github.com/mmpro/ac-api-express-extensions/compare/v0.2.6..v0.2.7) (2021-02-06 06:00:38)


### Bug Fix

* **Misc:** Package update | MP | [0700b192cc741d1fdea4827f1143711d35226558](https://github.com/mmpro/ac-api-express-extensions/commit/0700b192cc741d1fdea4827f1143711d35226558)    
Package update
<a name="0.2.6"></a>

## [0.2.6](https://github.com/mmpro/ac-api-express-extensions/compare/v0.2.5..v0.2.6) (2021-01-27 09:20:58)


### Bug Fix

* **Misc:** Updated packages | MP | [e59d3fd24071e7ca1eab534a8f6b03beb8d58df9](https://github.com/mmpro/ac-api-express-extensions/commit/e59d3fd24071e7ca1eab534a8f6b03beb8d58df9)    
Updated packages
<a name="0.2.5"></a>

## [0.2.5](https://github.com/mmpro/ac-api-express-extensions/compare/v0.2.4..v0.2.5) (2020-12-06 15:17:11)


### Bug Fix

* **apidocRoute:** Make prepareDocumentation available | MP | [db8c30a03be01560f76aa13ff6114981aaedff30](https://github.com/mmpro/ac-api-express-extensions/commit/db8c30a03be01560f76aa13ff6114981aaedff30)    
In order to create manual docs, the prepareDocumentation function is now publicly available
### Chores

* **Misc:** Updated packages | MP | [0dc459478a7905911892c1d60a4687c4bcec344a](https://github.com/mmpro/ac-api-express-extensions/commit/0dc459478a7905911892c1d60a4687c4bcec344a)    
Updated packages
<a name="0.2.4"></a>

## [0.2.4](https://github.com/mmpro/ac-api-express-extensions/compare/v0.2.3..v0.2.4) (2020-11-23 15:33:18)


### Bug Fix

* **allParams:** Minor typo fix | MP | [ea5e24bef42010850c747e731aa3f6ebf160d96a](https://github.com/mmpro/ac-api-express-extensions/commit/ea5e24bef42010850c747e731aa3f6ebf160d96a)    
Clone before adding variable all to function
<a name="0.2.3"></a>

## [0.2.3](https://github.com/mmpro/ac-api-express-extensions/compare/v0.2.2..v0.2.3) (2020-11-23 14:16:25)


### Bug Fix

* **allParams:** Use a clone of sent params for signed payloads | MP | [f34665af100e27c294ea86a0414594c0a800d3ce](https://github.com/mmpro/ac-api-express-extensions/commit/f34665af100e27c294ea86a0414594c0a800d3ce)    
allParams will be sanitized and enhanced, e.g. with defaultValues. So there might be a payload difference to the originally signed payload. To check the signed payload/hash we must check the original payload.
<a name="0.2.2"></a>

## [0.2.2](https://github.com/mmpro/ac-api-express-extensions/compare/v0.2.1..v0.2.2) (2020-11-17 12:40:19)


### Bug Fix

* **sanitizer:** Update ac-sanitizer | MP | [a3c179717ed9c08e4664809ff4be21ca4396b00d](https://github.com/mmpro/ac-api-express-extensions/commit/a3c179717ed9c08e4664809ff4be21ca4396b00d)    
Update ac-sanitizer
<a name="0.2.1"></a>

## [0.2.1](https://github.com/mmpro/ac-api-express-extensions/compare/v0.2.0..v0.2.1) (2020-11-15 13:43:23)


### Bug Fix

* **Misc:** Add helper function to find deprecated fields | MP | [fd7a1368f8a38f25fc74a37a9df31c8c2ec63e18](https://github.com/mmpro/ac-api-express-extensions/commit/fd7a1368f8a38f25fc74a37a9df31c8c2ec63e18)    
Add helper function find marked fields, e.g. deprecated fields.
### Chores

* **Misc:** Updated ac-sanitizer | MP | [f908852a6173cba979574b4cbcafaab253356dba](https://github.com/mmpro/ac-api-express-extensions/commit/f908852a6173cba979574b4cbcafaab253356dba)    
Updated ac-sanitizer
* **sanitizer:** Updated packages | MP | [5e2a41f42e5b96c45514caa7f293b7c5dff39aa9](https://github.com/mmpro/ac-api-express-extensions/commit/5e2a41f42e5b96c45514caa7f293b7c5dff39aa9)    
Updated packages
<a name="0.2.0"></a>
 
# [0.2.0](https://github.com/mmpro/ac-api-express-extensions/compare/v0.1.11..v0.2.0) (2020-11-15 10:45:31)


### Feature

* **Misc:** New function to return defaultValues | MP | [e9dcc9ad99f1be73a20e1ab9e19b626907308507](https://github.com/mmpro/ac-api-express-extensions/commit/e9dcc9ad99f1be73a20e1ab9e19b626907308507)    
Added a new function to return defaultValues based on APIdoc definitions
<a name="0.1.11"></a>

## [0.1.11](https://github.com/mmpro/ac-api-express-extensions/compare/v0.1.10..v0.1.11) (2020-11-09 20:57:53)


### Bug Fix

* **sanitizer:** Updated sanitizer | MP | [6bfa2e15fa339ecf7ef031644baee196907f456e](https://github.com/mmpro/ac-api-express-extensions/commit/6bfa2e15fa339ecf7ef031644baee196907f456e)    
Sanitizer now support file extensions  
Related issues: [Sanitizer now support file extensions/issues#undefined](https://github.com/Sanitizer now support file extensions/issues/undefined)
<a name="0.1.10"></a>

## [0.1.10](https://github.com/mmpro/ac-api-express-extensions/compare/v0.1.9..v0.1.10) (2020-11-09 15:47:01)


### Bug Fix

* **sanitizer:** Updated ac-sanitizer | MP | [cf857f083835da31074a21d9710ea48171269d57](https://github.com/mmpro/ac-api-express-extensions/commit/cf857f083835da31074a21d9710ea48171269d57)    
String now support convert options
<a name="0.1.9"></a>

## [0.1.9](https://github.com/mmpro/ac-api-express-extensions/compare/v0.1.8..v0.1.9) (2020-11-01 11:10:05)


### Bug Fix

* **sanitizer:** Range can be a function, required condition can be a value | MP | [a6347203cc643d8c137039267aee620a84084a1a](https://github.com/mmpro/ac-api-express-extensions/commit/a6347203cc643d8c137039267aee620a84084a1a)    
Use rangeDef if you want to use a function (e.g. timestamp) as range. Required for can now have a value to check for as requirement condition.
<a name="0.1.8"></a>

## [0.1.8](https://github.com/mmpro/ac-api-express-extensions/compare/v0.1.7..v0.1.8) (2020-10-31 16:29:08)


### Bug Fix

* **apidocRoute:** Add optional path parameter  | MP | [668b3a599d276de4f1c269747d7596f5fa45711f](https://github.com/mmpro/ac-api-express-extensions/commit/668b3a599d276de4f1c269747d7596f5fa45711f)    
If controller name does not match path (e.g. DownloadLogsController vs /download) you can now set the path manually.
<a name="0.1.7"></a>

## [0.1.7](https://github.com/mmpro/ac-api-express-extensions/compare/v0.1.6..v0.1.7) (2020-10-27 13:24:09)


### Bug Fix

* **sanitizer:** Use requiredFor on all object levels | MP | [4ef062e5023938b8f4b1b5adaf02dacef6321217](https://github.com/mmpro/ac-api-express-extensions/commit/4ef062e5023938b8f4b1b5adaf02dacef6321217)    
Use requiredFor on all object levels to determine requirement
### Chores

* **Misc:** Updated packages | MP | [9111bb964e3b1d905aa92b6a46dca29f1746b9c7](https://github.com/mmpro/ac-api-express-extensions/commit/9111bb964e3b1d905aa92b6a46dca29f1746b9c7)    
Updated packages
<a name="0.1.6"></a>

## [0.1.6](https://github.com/mmpro/ac-api-express-extensions/compare/v0.1.5..v0.1.6) (2020-10-17 15:12:44)


### Bug Fix

* **sanitizer:** Added date | MP | [2675623fe5fcf86ed39ce4c46e3e39bb6fd516a2](https://github.com/mmpro/ac-api-express-extensions/commit/2675623fe5fcf86ed39ce4c46e3e39bb6fd516a2)    
Added date
<a name="0.1.5"></a>

## [0.1.5](https://github.com/mmpro/ac-api-express-extensions/compare/v0.1.4..v0.1.5) (2020-10-17 14:15:45)


### Bug Fix

* **sanitizer:** Add RGB, hexColor and ratio | MP | [cfc4a0aa7470e8447e23a6007b3f60c73d10e482](https://github.com/mmpro/ac-api-express-extensions/commit/cfc4a0aa7470e8447e23a6007b3f60c73d10e482)    
Add RGB, hexColor and ratio
<a name="0.1.4"></a>

## [0.1.4](https://github.com/mmpro/ac-api-express-extensions/compare/v0.1.3..v0.1.4) (2020-10-17 13:24:21)


### Bug Fix

* **sanitizer:** Sanitizer now supports gps | MP | [6f7606be8bfd199ce7ea94787e7a321f52997699](https://github.com/mmpro/ac-api-express-extensions/commit/6f7606be8bfd199ce7ea94787e7a321f52997699)    
Sanitizer now supports gps
<a name="0.1.3"></a>

## [0.1.3](https://github.com/mmpro/ac-api-express-extensions/compare/v0.1.2..v0.1.3) (2020-10-01 09:45:12)


### Bug Fix

* **apidocRoute:** Minor fix if route action is not available | MP | [36bc8675ffcc46b0b0f4324240d5cc47ad07f120](https://github.com/mmpro/ac-api-express-extensions/commit/36bc8675ffcc46b0b0f4324240d5cc47ad07f120)    
Minor fix if route action is not available yet
### Chores

* **Misc:** Updated packages | MP | [5bcf014b889dc58db7982b4bc0c0442b3413a267](https://github.com/mmpro/ac-api-express-extensions/commit/5bcf014b889dc58db7982b4bc0c0442b3413a267)    
Updated packages
<a name="0.1.2"></a>

## [0.1.2](https://github.com/mmpro/ac-api-express-extensions/compare/v0.1.1..v0.1.2) (2020-09-01 13:57:41)


### Bug Fix

* **Misc:** Improved handling of required for in apidocs | MP | [6442cb0e0dcd683fc272121a533cd0de0407c0b9](https://github.com/mmpro/ac-api-express-extensions/commit/6442cb0e0dcd683fc272121a533cd0de0407c0b9)    
conditions in requiredFor is now an object with properties field and optional op(eration).
### Chores

* **Misc:** Updated packages | MP | [e24cb945834b9cac8915128f4a2dfff44bb245d3](https://github.com/mmpro/ac-api-express-extensions/commit/e24cb945834b9cac8915128f4a2dfff44bb245d3)    
Updated packages
<a name="0.1.1"></a>

## [0.1.1](https://github.com/mmpro/ac-api-express-extensions/compare/v0.1.0..v0.1.1) (2020-08-22 17:43:09)


### Bug Fix

* **sanitizer:** Add defaultsTo value if no value is set | MP | [8fde551c0d64e6dfe3bb99c622920ac93d67ddd2](https://github.com/mmpro/ac-api-express-extensions/commit/8fde551c0d64e6dfe3bb99c622920ac93d67ddd2)    
Add defaultsTo value if no value is set
### Chores

* **Misc:** Updated packages | MP | [adc42e1956248e6527fa76906bee21757b6ea605](https://github.com/mmpro/ac-api-express-extensions/commit/adc42e1956248e6527fa76906bee21757b6ea605)    
Updated packages
<a name="0.1.0"></a>
 
# [0.1.0](https://github.com/mmpro/ac-api-express-extensions/compare/..v0.1.0) (2020-08-16 10:09:30)


### Feature

* **Misc:** Initial version of this package | MP | [1b73d63ca4e6b0b4a8f0594117a4dbd8bbdeb75a](https://github.com/mmpro/ac-api-express-extensions/commit/1b73d63ca4e6b0b4a8f0594117a4dbd8bbdeb75a)    
Initial version of this package
### Bug Fix

* **apidocRoute:** Never cache apidocs | MP | [20ab8e8ed773c5a478694fb4a452155e18d0c142](https://github.com/mmpro/ac-api-express-extensions/commit/20ab8e8ed773c5a478694fb4a452155e18d0c142)    
Never cache apidocs by setting the appropriate header
### Chores

* **Misc:** Updated packages | MP | [b63dab07846dd908d0df64104729c660dbd25ff7](https://github.com/mmpro/ac-api-express-extensions/commit/b63dab07846dd908d0df64104729c660dbd25ff7)    
Updated packages
undefined