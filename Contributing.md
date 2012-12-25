Wow, you want to contribute?  That's awesome!  Thanks!

To make things easier on you, here are some notes and guidelines.  The [[rest of the wiki | Home]] may also be useful.

## Recommendations

### Develop in a Virtual Machine

It's recommended to develop Maid within a Virtual Machine (e.g. [Vagrant](http://vagrantup.com/)), just so you don't accidentally end up harming your main machine.  Ubuntu 12.04 (Precise) is preferred as of 2012-09-11.  Please read through the comments in this project's `Vagrantfile` for more details.

To get started:

    vagrant up

### Ruby versions

Support 1.8.7 and 1.9.3 as much as possible.

### Style

It's encouraged that you follow https://github.com/bbatsov/ruby-style-guide (as long as it works in Ruby 1.8.7).

If you find code that doesn't follow that style guide, please update the code in Maid.  (It's not the style @benjaminoakes originally wrote Maid in, so it's an adjustment, but hopefully one many people can adjust to.  That is, it's an agreed-upon style from the Ruby community.)

Please keep lines under 120 characters so they can be easily reviewed in GitHub

### Documentation

Use Markdown, as understood by YARD.  Run `yard` to generate.

## Patches/Pull Requests

* Fork the project.
* Make your feature addition or bug fix.  (In a topic branch, preferrably.)  Please follow the style recommendations (see above).
* **Add specs for it.** This is important so I don’t break it in a future version unintentionally.
* Commit, do not mess with rakefile, version, or history. (if you want to have your own version, that is fine but bump version in a commit by itself I can ignore when I pull)
* Send me a pull request. Bonus points for topic branches.

Each milestone has a branch **with the same name**.  If you know where it should go, please open a pull request on the milestone branch rather than `master`.
