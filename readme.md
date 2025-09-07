# Clay web template

A template to get started with the clay HTML renderer in the browser.

```sh
git clone https://github.com/godalming123/clay-web-template.git
cd clay-web-template
git submodule update --init --depth 1
./build.sh
# start local http server at build
```

# Todo

- Add better documentation
- Be able to detect more browser events from the c code:
  - Keyboard events other then the keys up, down and d being pressed
- Scrolling the debug menu does not work
- The accessibility is awful ([clay issue](https://github.com/nicbarker/clay/issues/434))
- The high performance animation does not work
