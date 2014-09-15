You can easily deploy your theme just a little configuration and one command. On your `Gruntfile.js`, you have the following config:

```
edools_deploy: {
  options: {
    domain: 'your_domain',
    theme: 'your_theme_id',
    token: 'your_authorization_token',
    package_file: '<%= theme.public %>/<%= pkg.name %>.zip'
  },
  dist: {
    files: [
      {expand: true, cwd: '<%= theme.dist %>/' ,src: ['**']}
    ]
  }
},
```

You just need to fill this config block with your own theme values, save the file, and run on your console:

```
$ grunt deploy
```
Your theme will be built and deployed in little time to your school's site.