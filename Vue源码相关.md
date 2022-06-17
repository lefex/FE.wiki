### 获取页面vue实例

```js
var findVM = function(el) {
  if (!el) {
    return;
  }

  let children = el.children;
  if (!children) {
    return;
  }

  for (let i = 0; i < el.children.length; i++) {
    if (el.children[i].__vue__) {
      console.log(el.children[i].__vue__);
    }
    else {
      findVM(el.children[i]);
    }
  }
}

findVM(document.body);
```