## Common Issues
### The autocomplete isn't working
Make sure the syntax language is set to **'Sonic Pi'**, _not_ 'Ruby'. You can find the syntax language to the right hand side of the bottom bar:

![Syntax language button](https://aws1.discourse-cdn.com/standard20/uploads/sonic_pi/original/2X/e/ebeac350ab6eed00e34005a4b4a70c670751098c.png)

### External synths aren't working
You may need to add the following line to the top of your code to enable external synths:
``` ruby
__thread_locals.set(:sonic_pi_mod_sound_use_external_synths, true)
```
See [sonic-pi-net/sonic-pi#3103](https://github.com/sonic-pi-net/sonic-pi/issues/3103) for more info.
