Once you have configured a script, it consists of a number of JSON files - one for the script itself, and one each for the configured paths.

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

Note that each file has an `id` property which matches the filename. Feel free to adjust these by hand. *Note* however that you _must_ keep the filename and `id` property in sync or Formicido will refuse to process the file.

Here's an example of those files renamed with more meaningful identifiers and filenames:

```bash
andrew@my-computer:~/src/monitor/data$ tree
.
├── paths
│   ├── my-first-path.json
│   └── Sy3ywfDje.json
└── scripts
    ├── BJz2tMvje.json
    └── my-first-script.json
```

Note the renamed script file has a new id:

```bash
andrew@my-computer:~/src/monitor/data$ cat scripts/my-first-script.json 
{
 "id": "my-first-script",
 "name": "My first script",
 "paths": [
  "my-first-path"
 ]
}
```

As does the renamed path file:

```bash
andrew@my-computer:~/src/monitor/data$ cat paths/my-first-path.json 
{
 "id": "my-first-path",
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