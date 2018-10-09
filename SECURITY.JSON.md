## what is security.json?
* security.json is the core artifact from the \_spartan app. After you answer a few questions about your app, spartan will generate this JSON file reflecting the security policy of your application based upon your answers. 

## policy makeup
### Application Metadata

* "**policyId**": "d8d4c7e22fa437daccc507e90b514329", => automatically generated. Useful for tracking purposes
* "**applicationType**": "Web", => String, options: 'Desktop, Web, Mobile, Embedded/IoT, API'
* "**internetFacing**": true, => Boolean, options: true or false, _default: true_
* "**hostname**": "localhost", => String, _default: localhost_
* "**deployment**": "locally hosted", => String, _default: locally hosted_
* "**integrityService**": [ "openssl", "shasum"], => Array, options: _oppenssl_ or _shasum_ _default: shasum_

### Application Dependencies
* "**enabled**": true, => Boolean, _default : true_
* "**compensatingControl**": false, => Boolean, _default: false_
* "**auditOptions**": [ "npm audit", "snyk"], => Array, options: _npm audit_ or _synk_ _default: synk_
* "**autoFix**": false, => Boolean, _default: false_
* "**pathToReport**": "/var/log/npm-audits/" => String, looks for locally defined path first

### Access Controls
* "**enabled**": true, => Boolean, _default: true_
* "**compensatingControl**": false, => Boolean, _default: false_
* "**authenticationPolicy**": 
   *  "**authenticationRequired**": true, => Boolean, _default: true_
   * "**supportedMethods**": ["uname/passwd","oauth","saml","openid","jwt"], => Array, options: _ "uname/passwd","oauth","saml","openid","jwt"_ (can choose any/all of these), _default : uname/passwd, oauth_
   * "**passwords**":  => define your password policy
      * "**minLen**": 12, => Number (integer), _default: 12_
      * "**maxLen**": 24, => Number (integer), _default: 24_
      * "**regex**": "/[a-z]{3}[A-Z]{3}[0-9]{3}[! @#$%^&*<`]{3}/", => RegEx String, _default: 3 uppercase, 3 lowercase, 3 numbers, 3 special characters (! @#$%^&*<)_
      * "**expires**": 0, => Number, _default: 0 (e.g never expires)_
      * "**supportedHashes**": ["bcrypt","scrypt","sha512"], => Array, _bcrypt only at this point_
      * "**lockout**":  => when will users be locked out of their accounts
          * "**attempts**": 3, => Number,_ default : 3_
          * "**automaticReset**": 60000, => Number (milliseconds), _default : 60000 (10 minutes)_
          * "**tarpitDefault**": 1000, => Number (milliseconds), _default : 1000 (1 second)
      * "**mfaRequired**": false => Boolean, _default: false_
     * "**authorization**":  => definition of roles in the application
       * "**authorizationRequired**": false, => Boolean, _default:false_
       * "**supportedTypes**": ["flat","rbac"], => Array, options: "flat","rbac" _default: "flat","rbac"_
       * "**rbacPolicy**": 
         * "**roles**": ["user","moderator","admin"], => Array, _default: "user","moderator","admin"_
         * "**permissions**": ["read","write","create","delete","approve","reject"] => Array, _default:"read","write","create","delete","approve","reject"_
### Form Protections
* "**enabled**": true, => Boolean, **_default: true_**
* "**compensatingControl**": false, => Boolean, _default: false_
* "**config**":
  * "**autocompleteAllowed**": false, => Boolean, _default: false_
      "**acceptJsonContent**": false, => Boolean, _default: false_
      "**allowMethodOverride**": false => Boolean, _default: false_
### Sessions
* "**sessionPolicy**": 
  * "**enabled**": true, => Boolean, _default: true_
  * "**compensatingControl**": false, => Boolean, _default: false_
  * "**config**": 
     * "**id**": 
     * "**length**": 128, => Number, _default: 128_
       * "**entropy**": [64,"prng","sha1"], => Array, _bits, generation method, generation algorithm_
       * "**invalidOnLogout**": true, => Boolean, _default :true_
       * "**regenerateOnAuth**": true, => Boolean, _default: true_
       * "**forceLogoutOnWindowClose**": true => Boolean, _default:true_
     * "**duration**": 
       * "**idle**": 900, => Number (seconds), _default: 900 (15 minutes)_
       * "**ttl**": 3600, => Number (seconds), _default: 3600 (1 hour)_
       * "**automaticRenewal**": false => Boolean, _default: false_
     * "**cookies**": 
       * "**prefixes**": ["_Host","_Secure"], => Array, _default: "_Host","_Secure"_
       * "**name**": "", => String
       * "**maxAge**": 360000, => Number (milliseconds) _default: ttl * 1000_
       * "**httpOnly**": true, => Boolean, _default: true_
       * "**secure**": true, => Boolean, _default: true_
       * "**sameSite**": "strict", => String, options: "strict", "weak" _default: 'strict'_
       * "**domain**": null, => String, _default: null_
       * "**path**": "/" => String, _default: '/'_
    * "**csrfSettings**": 
       * "**secretLength**": 64, => Number, _default: 64_
       * "**saltLength**": 24, => Number, _default: 24_
       * "**ignoreMethods**": ["head","options","get"], => Array, options: all http methods, _default: "head","options","get"_
       * "**allowHiddenToken**": true, =>  Boolean, _default: true_
       * "**validateToken**": true, => Boolean, _default: true_
     * "**concurrentLogins**": false Boolean, _default: false_
### API Protection
* "**apiPolicy**": 
  * "**enabled**": true, => Boolean, _default: true_
  * "**compensatingControl**": false, Boolean, _default: false_
  * "**rateLimiting**": 
     * "**maxRequests**": 500, => Number, _default: 500_
     * "**withinTimeframe**": 60 => Number (minutes) _default: 60_
   * "**jwt**": 
     * "**issuer**": null, => String, _default: null_
     * "**audience**": null, => String, _default: null_
     * "**exp**": 600, => Number (seconds), _default: 600_
     * "**nbf**": null, => Date _"Not Before_, _default: null_