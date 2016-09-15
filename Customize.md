# Customize gh-wiki-gen

### More details coming soon!

In the meantime, please refer to lib/docParser.js and lib/docGenerator.js. For custom parsing you just have to inherit from DocParser and override what you want to change. For custom generation you simply have to inherit from  DocGenerator and override what you want to change.

To use a custom parser or generator simply pass your instance in via the options object to Parser:
```javascript
var wg = require('gh-wiki-gen')();
var parser = new wg.Parser({
  parser: (my custom parser instance),
  generator: (my custom generator instance)
});
parser.parse();
```
