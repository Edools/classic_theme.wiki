**Q**: When I run `bower install`, I get the following error:
```
$ bower install
bower                            retry Request to http://edools-bower.herokuapp.com/packages/json3 failed with ETIMEDOUT, retrying in 1.5s
bower                            retry Request to http://edools-bower.herokuapp.com/packages/es5-shim failed with ETIMEDOUT, retrying in 1.9s
bower                            retry Request to http://edools-bower.herokuapp.com/packages/font-awesome failed with ETIMEDOUT, retrying in 2.0s
```
What do I do?

**A**: Remove the `registry` property from your `.bowerrc` file and run the command again.