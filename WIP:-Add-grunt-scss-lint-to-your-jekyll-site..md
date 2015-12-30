# Install `grunt-scss-lint` 

`npm install grunt-scss-lint --save-dev`

Install `gem scss-lint`:

`gem update --system && gem install scss-lint`

_Add this line to the readme file of your project_

## Scss-lint task:

If you use 'load-grunt-tasks' do nothing.

Else:
Enabled inside your Gruntfile with this line of JavaScript
`grunt.loadNpmTasks('grunt-scss-lint');`

## Scss-lint configuration:

Add `.scss-lint.yml` file to project's root:

Example file:

```
# Configuration scss-lint for THESITE

linters:
  ColorKeyword:
    enabled: false

  ColorVariable:
    enabled: false

  HexLength:
      enabled: false

  HexNotation:
      enabled: false

  IdSelector:
      enabled: false

  LeadingZero:
    enabled: false

  NestingDepth:
    max_depth: 6

  PropertySortOrder:
    enabled: false

  SelectorDepth:
    max_depth: 5

  SelectorFormat:
    exclude:
      - 'app/_scss/main.scss'

```

## The scsslint task

```
grunt.initConfig({
...
  scsslint: {
    allFiles: [
      '<%= yeoman.app %>/_scss/**/*.scss'
    ],
    options: {
      config: '.scss-lint.yml',
      exclude: '<%= yeoman.app %>/_scss/_code.scss',
      colorizeOutput: true,
      force: true
    }
  }
}
```

## Add to watcher:

```
watch: {
  scsslint: {
    files: ['<%= yeoman.app %>/_scss/*.scss'],
    tasks: ['scsslint']
  },
}
```

## Add to `serve task`

```

...
concurrent: {
  server: [
    'bootlint',
    ...
  ],
},
...

```



 
