To build locally it is first necessary to install ```ruby``` and ```ruby-dev```:

```sudo apt install -y ruby ruby-dev```.

Next, it's necessary to install ```jekyll``` and ```bundler```. This should most likely by
a user install, but I live hard and fast so:

```sudo gem install jekyll bundler```,

will do the trick.

Finally, move to the root of this project and run:

```sudo bundle install```.

Everything should now be setup to test and build locally with:

```bundle exec jekyll serve```.