## Script file format

Once your script is created, you should be able to view it in your configured data folder.

For example:
```bash
andrew@my-computer:~/src/monitor/data$ tree
.
├── paths
│   ├── SJm8A0kal.json
│   └── Sy3ywfDje.json
└── scripts
    ├── B1-WIJeTl.json
    └── BJz2tMvje.json
```

You might want to inspect the content of one of these scripts:

```bash
andrew@my-computer:~/src/monitor/data$ cat scripts/B1-WIJeTl.json 
{
 "id": "B1-WIJeTl",
 "name": "My first script",
 "paths": [
  "SJm8A0kal"
 ]
}
```

And then look at the path file this script references:

```bash
andrew@my-computer:~/src/monitor/data$ cat paths/SJm8A0kal.json 
{
 "id": "SJm8A0kal",
 "steps": [
  {
   "id": "B1CL0016g",
   "step": "navigate",
   "args": {
    "url": [
     "https://www.w3schools.com/html/html_examples.asp"
    ]
   }
  },
  {
   "id": "r1JO0C1pe",
   "step": "click-then-wait-for-new-location",
   "args": {
    "query-selector": [
     ".w3-navbar a[title='JavaScript Tutorial']"
    ]
   }
  }
 ],
 "name": "My first path"
}
```