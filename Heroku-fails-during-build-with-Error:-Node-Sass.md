If during build, `error /tmp/build_1bb645c1/node_modules/node-sass: Command failed.`

On 16 December 2016, Heroku [changed](https://devcenter.heroku.com/changelog-items/2306) the Node version to 16.13.1 (which was previously 12.16.2). Since we have dependencies such as `node-sass v4.14.1` which requires Node v14, we need to specify the Node version Heroku should use.

* First, we need to use multiple buildpacks, which will specify to install Node firsth then install Ruby ([Read more from Heroku](https://devcenter.heroku.com/articles/ruby-support#installed-binaries)).

**Please make you install them in the order below**

> ```
> $ heroku buildpacks:add heroku/nodejs
> $ heroku buildpacks:add heroku/ruby
> ```

* Verify that the buildpacks are installed

> ```
> $ heroku buildpacks
> ```

> > \>>>
> 1. heroku/nodejs
> 2. heroku/ruby

* If buildpacks are not in the order above, remove each of them and add them again. If, for example, `ruby` comes first, you can just remove it, then add it again as below.

> ```
> $ heroku buildpacks:remove heroku/ruby
> ```
> Add it again
> ```
> $ heroku buildpacks:add heroku/ruby
> ```

> Now you should have the correct ordering.

* Specify correct Node version in `package.json` ([As referenced on stackOverflow](https://stackoverflow.com/a/70396981/8050183))

> ```
> {
>   ...
>   "engines": {
>     "node": "14.x"
>   },
>   ...
> }
> ```

* Make sure to run `$ yarn install` to update your dependencies based on the new Node version.

> This happens because your application contains a Yarn lockfile `yarn.lock` which does not match the dependencies in `package.json`. This can happen if you use npm to install or update a dependency instead of Yarn.

* If applicable commit to Git and Deploy!