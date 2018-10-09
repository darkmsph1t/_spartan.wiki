_spartan command line options
If you just type `_spartan` at the command line without any keywords, flags or options, you'll get the help screen which shows all of the available options

1. **\_keywords**
    * There's really only one keyword: `init`. This will run the configuration wizard, unless you also use the `y | Y` flag to just accept the defaults and use the canned policy like this: `$ _spartan init -y` OR `$ _spartan init -yes`
1. **\_flags**
    * `-d | -default` : builds a preconfigured, default security policy and `security.js`. Word of warning that the default policy is fairly strict, so you may need to adjust it so it works for you
    * `-f | -force` : force a complete regeneration of the boilerplate code defined in `security.js`. Typically used after making a manual adjustment to the security.json file.
    * `-u | -update` : updates the latest policy as defined in security.json (see notes below on `security.js`)
    * `-n | -no-overwrite` : creates a new policy and `security.js` file without overwriting the previous files. The filename will have the policy number appended.
1. **\_options**
    * _update by section_ : admittedly, the wizard is kind of long. If you know what section you want to update, simply append the section name to the end of the update command like this: `$ _spartan -u 'cachePolicy'`. This will take you to the portion of the questionnaire which addresses this topic. Before you ask, yes, there's a PR in the works to be able to do direct updates from the command line.
    * `delete` : deletes the most recent security.json _**AND**_ the security.js files. It _does not_ remove any of the dependencies from `package.json`, **unless** it is run with the `-force` flag like this: `$ _spartan -f delete`
    * `set-as-default` : sets the latest policy as the default. Any future policies generated with the default option will reference this policy.