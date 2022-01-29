If during build, `error /tmp/build_1bb645c1/node_modules/node-sass: Command failed.`

So on 16 December 2016, Heroku [changed](https://devcenter.heroku.com/changelog-items/2306) the Node version to 16.13.1 (which was previously 12.16.2). Since we have dependencies such as `node-sass v4.14.1` which requires Node v14, we need to specify the Node version Heroku should use.

* First, we need to use multiple buildpacks to first install Node then install Ruby ([Heroku](https://devcenter.heroku.com/articles/ruby-support#installed-binaries)). **Please make you install them in the order below**

> ```
> $ heroku buildpacks:add heroku/nodejs
> $ heroku buildpacks:add heroku/ruby
> ```

* Verify the buildpacks are installed

> ```
> $ heroku buildpacks
> ```

> > \>>>
> 1. heroku/nodejs
> 2. heroku/ruby

* If buildpacks are not in order, remove each of them and add them again. If, for example, `ruby` comes first, remove it, then add it again with the previous step.

> ```
> $ heroku buildpacks:remove heroku/ruby
> ```
> Add it again
> ```
> $ heroku buildpacks:add heroku/ruby
> ```

* Specify correct Node version in `package.json` ([StackOverflow](https://stackoverflow.com/a/70396981/8050183))

> ```
> {
>   ...
>   "engines": {
>     "node": "14.18.3"
>   },
>   ...
> }
> ```

* Deploy!