_spartan command line options

1. **keywords**
    * There's really only one keyword: `init`. This will run the configuration wizard, unless you also use the `y | Y` flag to just accept the defaults and use the canned policy like this: `$ _spartan init -y` OR `$ _spartan init -yes`
1. **flags**
    * `-v, --version` : _spartan version number
    * `-D, --default` : builds a preconfigured, default security policy and `security.js`. Word of warning that the default policy is fairly strict, so you may need to adjust it so it works for you
    * `-f, --force` : force a complete regeneration of the boilerplate code defined in `security.js`. Typically used after making a manual adjustment to the security.json file.
    * `-u, --update` : updates the latest policy as defined in security.json (see notes below on `security.js`)
    * `--no-overwrite` : creates a new policy and `security.js` file without overwriting the previous files. The filename will have the policy number appended.
    * `--del, --delete` : deletes the most recent security.json _**AND**_ the security.js files. It _does not_ remove any of the dependencies from `package.json`, **unless** it is run with the `F` option like this: `$ _spartan --delete F`
    * `--set-as-default` : sets the latest policy as the default. Any future policies generated with the default option will reference this policy.
    * `-R, --reset-default` : Restores the default policy to factory settings. Requires wget
    * `-i, --integrity` : SHA384 hash of the existing policy. Requires shasum
    * `-h, --help` : listing of these keywords and options. If you just type `_spartan` at the command line without any keywords, flags or options, you'll get the help screen which shows all of the available options

**Options on deck**
* `--deploy` : pushes your app to the delivery platform of you specify during the policy set up process
* _update by section_ : admittedly, the policy is kind of long. If you know what section you want to update, simply append the section name to the end of the update command like this: `$ _spartan -u 'cachingSettings'`. This will take you to the portion of the questionnaire which addresses this topic. Before you ask, yes, there's a PR in the works to be able to do direct updates from the command line.