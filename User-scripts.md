# Collection of user scripts

This is a small collection of scripts to readily be used as user scripts. If you want to share something, feel free!

## List all todos labeled with a specific label

```js
const LABEL_TO_LOOK_FOR = "#bug";

const result = flattenTodos(list)
  .filter(todo => todo.labels.some(l => l === LABEL_TO_LOOK_FOR))
  .map(todo => todo.title);

console.log(result.join("\n"));

function flattenTodos(list) {
  return list.reduce(
    (all, item) => [...all, item, ...flattenTodos(item.children)],
    []
  );
}
```

## Track times of all todos in a tree

```js
const result = flattenTodos(list)
  .reduce((trackedTimes, todo) => [...trackedTimes, ...todo.trackedTimes], [])
  .reduce((seconds, entry) => seconds + timeToSeconds(entry.trackedTime), 0);

console.log(secondsToTime(result));

function secondsToTime(seconds) {
  const h = Math.floor(seconds / 60 / 60);
  const m = Math.floor((seconds % (60 * 60)) / 60);
  const s = seconds % 60;
  return `${h}:${m}:${s}`;
}

function timeToSeconds(time) {
  const [hours, minutes, seconds] = time.split(':').map(num => parseInt(num));
  return hours * 60 * 60 + minutes * 60 + seconds;
}

function flattenTodos(list) {
  return list.reduce(
    (all, item) => [...all, item, ...flattenTodos(item.children)],
    []
  );
}
```