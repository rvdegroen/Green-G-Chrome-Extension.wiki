# Table of contents

- [What is Lodash?](#what-is-lodash-)
- [What did we use Lodash for?](#what-did-we-use-lodash-for-)
- [How did we implement Lodash?](#how-did-we-implement-lodash-)
- [Sources](#sources)

# What is Lodash?

The [Lodash website](https://lodash.com/) explains that:
"Lodash makes JavaScript easier by taking the hassle out of working with arrays, numbers, objects, strings, etc. Lodash’s modular methods are great for: Iterating arrays, objects, & strings, Manipulating & testing values and Creating composite functions".

This should also explain why we used Lodash: to make our life a bit easier.

# What did we use Lodash for?

We only used Throttle. On [this website](https://lodash.com/docs/4.17.15#throttle) it is stated that "throttle reates a throttled function that only invokes func at most once per every wait milliseconds".

The structure of throttle is as following: `_.throttle(func, [wait=0], [options={}])`

# How did we implement Lodash?

We implemented throttle as following:

```

const addMetaData = useCallback(
throttle((e, count, name) => {
setCount(count);
setName(name);

      setEnter(true);

      const x = e.clientX;
      const y = e.clientY;
      setLocation({ x, y });
      if (e.clientX > 275) {
        setDivStyle({
          left: `${x - 250}px`,
          top: `${y + 10}px`,
        });
      } else {
        setDivStyle({
          left: `${x}px`,
          top: `${y + 10}px`,
          opacity: 1,
          visibility: "visible",
        });
      }
    }, 100)

```

# Sources

- https://lodash.com/
- https://lodash.com/docs/4.17.15#throttle
