# Store:
状态容器，createStore函数可以生成store， createStore接收一个函数作为参数，返回新生成的store对象；
`import { createStore } from 'redux';
const store = createStore(fn);`
# State：
**Store**中某个时点的数据，别名快照，获取方法: store.getState();
`import { createStore } from 'redux';
const store = createStore(fn);

const state = store.getState();`
# Action:
State 的变化，会导致 View 的变化。但是，用户接触不到 State，只能接触到 View。所以，State 的变化必须是 View 导致的,提交一个Action才能改变State，从而改变View
## Action Creator [快捷方式，公共方法]
`const ADD_TODO = '添加 TODO';

function addTodo(text) {
  return {
    type: ADD_TODO,
    text
  }
}

const action = addTodo('Learn Redux');`
上面代码中，addTodo函数就是一个 Action Creator。
# store.dispatch()
dispatch 是一个方法，提交一个Action
`import { createStore } from 'redux';
const store = createStore(fn);

store.dispatch({
  type: 'ADD_TODO',
  payload: 'Learn Redux'
});`
结合 Action Creator，这段代码可以改写如下
`store.dispatch(addTodo('Learn Redux'));`
# Reducer
`const defaultState = 0;
const reducer = (state = defaultState, action) => {
  switch (action.type) {
    case 'ADD':
      return state + action.payload;
    default: 
      return state;
  }
};

const state = reducer(1, {
  type: 'ADD',
  payload: 2
});`

`// State 是一个对象
function reducer(state, action) {
  return Object.assign({}, state, { thingToChange });
  // 或者
  return { ...state, ...newState };
}

// State 是一个数组
function reducer(state, action) {
  return [...state, newItem];
}`
### 启用监听
`import { createStore } from 'redux';
const store = createStore(reducer);
store.subscribe(listener);`
### 解除监听
`let unsubscribe = store.subscribe(() =>
  console.log(store.getState())
);

unsubscribe();`

# Store三个方法：

store.getState()
store.dispatch()
store.subscribe()

#
`const reducer = combineReducers({
  a: doSomethingWithA,
  b: processB,
  c: c
})

// 等同于
function reducer(state = {}, action) {
  return {
    a: doSomethingWithA(state.a, action),
    b: processB(state.b, action),
    c: c(state.c, action)
  }
}`