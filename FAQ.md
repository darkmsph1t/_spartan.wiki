## FAQ!
1. _Can I write my own policy without going through the questionnaire?_
Sure. Just be sure to use the common template and leave the policy number component blank. `security.js` will only be generated based upon the existing format. Generation of `security.js` is an atomic process => if there's an error or typo, it _will not_ be generated at all. If the process is successful, a new policy number will be populated in the completed security.json file.
1. _Where can I see errors or logs for \_spartan processes?_
For the time being, logs are stored in the local directory. I'll eventually do a PR to offer a config.json file where this can be user specified. In the meantime, I suggest adding `_spartan_events.log` to .gitignore
1. _Can I define multiple policies?_
Sure. For now, \_spartan will only generate `security.js` from **the most recent** policy (according to the spartan event logs). I _have_ been giving some thought to adding a `-r [policy_number]` option to allow \_spartan to regenerate `security.js` based upon the reference number in each policy.
1. _What if I want to use different modules than the ones added in during the policy spec phase?_
Do you boo. \_spartan was developed and tested to work with a handful of specific modules with known configuration options. If you want to add/modify/delete configuration options in your app, or if you want to utilize other middleware, feel free! In this case, I would recommend disabling or removing \_spartan generated methods for the purposes of code clarity. Results may vary.
1. _Can I just arbitrarily change `security.json` without making any real changes to the code base?_
I mean, you can...but why? That kind of defeats the whole purpose. I would recommend running `_spartan -f` when you're done to regenerate security.js to avoid confusion down the line.
1. _If I decide later on to disable certain parts of the security policy, will this also be refelected in my main code base?_
Kinda. `security.js` will be regenerated and it will be missing the middleware from the disabled portions of the policy. If your code base references that missing middleware _anywhere_ you'll end up with a breaking error. As a general rule, anything you wire up, you'll need to be able to unwire. This was a purposeful design decision to encourage people to make policy changes with care/caution
1. _What's your problem with JWT?_
Not so much a _problem_ per se, but more of a concern with the ability to easily revoke JWTs in the event something goes awry. You're far awesomer than me if you want to build and implement your own revocation scheme for JWT in your application. I'd say if your app won't be internet-facing or doesn't have _any_ sensitive information to process or present back to users, then, sure, enjoy your JWT. 
