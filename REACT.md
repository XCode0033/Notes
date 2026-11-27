


```Typescript
`e:React.ChangeEvent<HTMLInputElement>`  // Goes inside the function method so typescript knows e.target.value exists.
-  `setTarget(e.target.value)`
```
```Typescript
< input 
`value={nickname}`             // What to show: comes from state.
`onChange={handleNicknameChange}` // What to run on every keystroke.
/>
```

```Typescript
// shorter version
< input value={nickname} onChange={(e) => setNickname(e.target.value)}/>

```