You can contribute by creating navs for maps that are not yet in the depot or improving existing ones.

To submit contributions you'll need to use Github's Pull Request system.

A few things to keep in note when contributing:
* If you're improving, try to mention everything that you changed. Nice to keep a changelog and easier to check it. Here's some examples:
  * Improved navigation in the rocket launcher area
  * Fixed back elevator not having edict linked
  * Added proper traversals for the acid jumping area.
* Add yourself to the 'Contributor' section of the json if you wish.
* Use the json 'Comment' section to mention anything in particular with the nav. Here's some examples:
  * Quad Damage secret doesn't work
  * Bots have trouble navigating around the cliff area.
* Be careful about corrupting some navs traversals, namely around jumps on moving entities.

# Uploading a new nav

After you finish doing your .nav file. Use Nav2Json to convert it into .navjson.
You can do this by drag and dropping the .nav file into nav2json program. Alternatively use the command line `nav2json -json <file>`

You'll need to fill in the map details. See the next section.

## Editing details

### In Json
If you open the .navjson with nodepad or equivalent, near the top you'll find a section like this:
```json
  "Map": {
    "Name": "Mechanical Tears",
    "Author": "DaZ",
    "Filename": "crdm2",
    "Urls": [
      "https://www.quaddicted.com/files/maps/multiplayer/crdm2.zip",
      "https://mpqarchive.pauked.com/index.php?view=viewcomments&review_link=17440"
     ]
  },
  "Contributors": [
    "JPiolho"
  ],
  "Comments": "",
```
In your case most likely they'll be empty with the exception of `Filename` field. Fill in the details for the map.
* **Name**: The map title
* **Author**: Who made the map
* **Filename**: BSP filename
* **Urls**: A list of urls where the map can be downloaded
* **Contributors**: A list of everyone that contributed to these nav files. The original author should always be the first.
* **Comments**: Anything you wish to comment on the navs, for example issues or things bots can't do.

### In Nav2json

You can actually add these details via parameters when calling nav2json.

* `-map-name <name>`: The map title
* `-map-author <author>`: Who made the map
* `-map-filename <filename>`: BSP filename
* `-map-url <url>`: A url where the map can be downloaded. You can add the parameter multiple times to add more urls.
* `-json-comment <comment>`: Anything you wish to comment on the navs, for example issues or things bots can't do.
* `-json-contributor <contributor>`: Name of the person that contributed to these navs. The original author should always be the first. You can add the parameter multiple times to add more contributors.

## Making a pull request

A pull request is basically a request to a github repository to apply your changes. In your case your change is adding a new nav file.

1. Fork the repository. There's a button at the top right of the page.
2. Navigate to the appropriate folder where your .navjson will be placed.
3. Upload your .navjson to that file. There's a button to upload files.
4. Make a pull request. There should be a message in the page showing you that you can create one.

Once the PR (Pull Request) is placed, someone will verify it and if everything is good it'll be approved and your nav will be added.

# Improving existing navs

This one is a bit more tricky than adding a new nav. But it's similar in process.

1. Download the most recent .nav for the nav you wish to improve.
2. Do your improvements
3. Convert the .nav to .navjson
4. Either re-fill the map details by hand or simply copy and replace the json section from the old .navjson. The idea is that the details don't change.
5. Upload your file to your fork and make a pull request.

There can be instances where the .nav had 'Patched' traversals, in which case when you saved over it they'll be gone. This is an issue that we're not sure yet how to solve other than providing the .navpatch files.
