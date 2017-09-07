Welcome to the Learn-reactjs-and-Concepts wiki!

## 0. Setup with webstrom
https://blog.jetbrains.com/webstorm/2015/05/ecmascript-6-in-webstorm-transpiling/

## 1. [**Lifecycle Methods** ](https://viblo.asia/p/vong-doi-cua-mot-component-trong-reactjs-voi-es6-aWj531qPZ6m)

> Every second the browser calls the tick() method. Inside it, the Clock component schedules a UI update by calling setState() with an object containing the current time. Thanks to the setState() call, React knows the state has changed, and calls render() method again to learn what should be on the screen. This time, this.state.date in the render() method will be different, and so the render output will include the updated time. React updates the DOM accordingly

`    render(){`
        `console.log("thiet la vi dieu");`
        `return(`
            `<div>`
                `<p>{this.state.date.toLocaleTimeString()}</p>`
            `</div>`
        `)`
    `} `

## 2. **Props vs State**

* If you don't use something in render(), it shouldn't be in the state.

* Props is read-only attribute, Props can only be derived from a parent component, but cannot be modified.

## 3. **Handling Event**
 [ event.preventDefault()](https://medium.com/@ericclemmons/react-event-preventdefault-78c28c950e46)

## 4. **List and Key**

> Keys help React identify which items have changed, are added, or are removed. Keys should be given to the elements inside the array to give the elements a stable identity.
