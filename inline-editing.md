```jsx
<StringEditable key='header'>
<h1>{value}</h1>
</StringEditable>

<StringEditable key='subheader'>
<h3>{value}</h3>
</StringEditable>
```


```jsx
<h1><StringEditable key='header' data={data} isEdit=true/></h1>
<h3><StringEditable key='subhead' data={data} isEdit=true/></h3>
```

```jsx
<StringEditable fieldName='header' data={data} isEdit=true tagName="h1" className="..."/>
```