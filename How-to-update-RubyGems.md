check behavior
```
$ bundle exec ./bin/cure precures
```

Commit changes

```
$ git commit -m 'Bump version to vx.x.x'
$ git tag vx.x.x
```

Build spec file

```
$ gem build cureutils.gemspec
```

Push the gem file to RubyGems

```
$ gem push cureutils-x.x.x.gem
```