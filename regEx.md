## Regular Expressions

### The below are the regular expressions to be given in validateExp section model fields in the configuration file. Unlike other regular expressions in readyGo regEx string should give \\\\\\\\ four times instead of \\\\ double escape chars.

Validate Email ``` "^[a-zA-Z0-9.!#$%&'*+\\\\/=?^_\\\\`{|}~-]+@[a-zA-Z0-9](?:[a-zA-Z0-9-]{0,61}[a-zA-Z0-9])?(?:\\\\.[a-zA-Z0-9](?:[a-zA-Z0-9-]{0,61}[a-zA-Z0-9])?)*$" ```