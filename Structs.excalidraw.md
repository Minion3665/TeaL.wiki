---

excalidraw-plugin: parsed
tags: [excalidraw]

---
==⚠  Switch to EXCALIDRAW VIEW in the MORE OPTIONS menu of this document. ⚠==


# Text Elements
Task
- id: integer (i64)
- description: string
- complete: bool
- parent: integer or None (Option<i64>) ^at6mIXsI

TaskTree
- id: integer (i64)
- description: string
- complete: bool
- children: Vec<TaskTree>
- level: integer (usize) ^d3gCZC8w

TaskAndChildMap
- task: Task
- child_map: HashMap<i64, Vec<Task>> ^WjoHLH6t

Converts to ^CDMwG6G1

Converts to ^r52G7FQ0

FlatTaskTreeElement
- level: integer (usize)
- last_under_parent: bool
- task: Task
- parent_ids: list of numbers (Vec<i64>) ^Wq2arYdN

Database
- connection: SqliteConnection ^RnuPFWhX

TaskTreeElement
- last_under_parent: bool
- task_tree: TaskTree
- parent_ids: list of numbers (Vec<i64>) ^LeuUdeRo

Public struct/enum ^wJsr7gAz

Private struct/enum ^P4N3Hw0R

Converts to/returns ^zQBQIePr

Contains ^CE7Gm91d

Key ^8YJ6NXjp

Returns ^LB33Ve4e

DisplayingTasksStates ^PtJhFDr8

DisplayingTaskFullscreenStates ^QmXhgzmL

StateData
- get_command_palette_text(self) -> string ^zWxuVD5h

Has enum variant ^QqxFk2Pt

Enum variant ^NqY4IODJ

Normal ^zuOE2Snw

Create ^u3B4U1Y6

Search ^Qawxw2nj

DisplayingTasksData
- selected_task: integer or None (Option<i64>)
- command_palette_text: string
- search_string: string or None (Option<String>) ^EgIEN4xp

DisplayingTaskFullscreenData
- command_palette_text: string
- task_id: integer (i64)
- selected_task: integer or None (Option<i64>) ^0SO3X8cc

Contains ^33OCaumQ

Contains ^wUTFce3s

Contains ^WvJMv1N7

TaskAndChildTrees
- task: Task
- children: Vec<TaskTree>
- level: integer (usize) ^sf1ValtK

Contains ^tsCFpVnY

Contains ^qNKQJK9t

Converts to ^kccUAPVn

Vec<T> Converts to ^mAF1EAmZ

Contains ^rSPCLYko

Converts to Vec<T> ^ZqIaRW5t

Converts to Vec<T> ^u4LLxxyf

Trait ^wp0aVltQ

Implemented by ^PosoFUFe

Implemented by ^befGwiuK

Quitting ^mZSIwUPj

DisplayingTasks
- DisplayingTasksStates
- DisplayingTasksData ^EgZMdns1

DisplayingTaskFullscreen
- DisplayingTaskFullscreenStates
- DisplayingTaskFullscreenData ^h0Xl3mPV

States ^bQYDXgCY

Returns Vec<T> ^VIOHbXx5

UI Application state: exhaustively stores the different states the application can be in, making sure each one is handled properly ^bYJTQb5D

Database-related structs: Store models from the database and the database connection, as well as keeping methods to access these ^4zLr8v3O

TUI rendering uses both of these in its rendering functions, CLI is stateless but must still contact the database ^AMvgRq9L

%%
# Drawing
```json
{
	"type": "excalidraw",
	"version": 2,
	"source": "https://excalidraw.com",
	"elements": [
		{
			"type": "text",
			"version": 726,
			"versionNonce": 1588865900,
			"isDeleted": false,
			"id": "at6mIXsI",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -514.4723296355678,
			"y": 547.4103597198118,
			"strokeColor": "#087f5b",
			"backgroundColor": "transparent",
			"width": 384,
			"height": 128,
			"seed": 1717909496,
			"groupIds": [],
			"roundness": null,
			"boundElements": [
				{
					"id": "u5BcXl0a-WOWzToy5kvaE",
					"type": "arrow"
				},
				{
					"id": "RktxA5opmJJhIFghb8vsk",
					"type": "arrow"
				},
				{
					"id": "wMRxyjqS8cRGSGiUgoPU0",
					"type": "arrow"
				},
				{
					"id": "d-2h48D70hbF0nH2B-U4d",
					"type": "arrow"
				},
				{
					"id": "S64yj6DFySjhHgTarPcDF",
					"type": "arrow"
				}
			],
			"updated": 1678277234494,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 1,
			"text": "Task\n- id: integer (i64)\n- description: string\n- complete: bool\n- parent: integer or None (Option<i64>)",
			"rawText": "Task\n- id: integer (i64)\n- description: string\n- complete: bool\n- parent: integer or None (Option<i64>)",
			"baseline": 120,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Task\n- id: integer (i64)\n- description: string\n- complete: bool\n- parent: integer or None (Option<i64>)"
		},
		{
			"type": "text",
			"version": 435,
			"versionNonce": 518935276,
			"isDeleted": false,
			"id": "d3gCZC8w",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -18.198539528536912,
			"y": 373.5049114656663,
			"strokeColor": "#087f5b",
			"backgroundColor": "transparent",
			"width": 252,
			"height": 154,
			"seed": 389177224,
			"groupIds": [],
			"roundness": null,
			"boundElements": [
				{
					"id": "u5BcXl0a-WOWzToy5kvaE",
					"type": "arrow"
				},
				{
					"id": "IHWjYVL0rxiUgaikgJR_7",
					"type": "arrow"
				},
				{
					"id": "0ME6DSXRFKxz-5KrTI44C",
					"type": "arrow"
				},
				{
					"id": "B0BFtJdH2cKWQjK5JtiKr",
					"type": "arrow"
				},
				{
					"id": "ImN0tduTl9oNB4c74yRdv",
					"type": "arrow"
				},
				{
					"id": "etnjz-sQrz956IekQSvBs",
					"type": "arrow"
				},
				{
					"id": "6l4VMXooCqOIm0JRpQ-0B",
					"type": "arrow"
				}
			],
			"updated": 1678277234494,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 1,
			"text": "TaskTree\n- id: integer (i64)\n- description: string\n- complete: bool\n- children: Vec<TaskTree>\n- level: integer (usize)",
			"rawText": "TaskTree\n- id: integer (i64)\n- description: string\n- complete: bool\n- children: Vec<TaskTree>\n- level: integer (usize)",
			"baseline": 146,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "TaskTree\n- id: integer (i64)\n- description: string\n- complete: bool\n- children: Vec<TaskTree>\n- level: integer (usize)"
		},
		{
			"type": "arrow",
			"version": 2994,
			"versionNonce": 190102636,
			"isDeleted": false,
			"id": "u5BcXl0a-WOWzToy5kvaE",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -38.866436294917776,
			"y": 401.2553481084274,
			"strokeColor": "#862e9c",
			"backgroundColor": "transparent",
			"width": 418.4261873887879,
			"height": 139.01721177940897,
			"seed": 1591325832,
			"groupIds": [],
			"roundness": {
				"type": 2
			},
			"boundElements": [
				{
					"type": "text",
					"id": "r52G7FQ0"
				}
			],
			"updated": 1678277235011,
			"link": null,
			"locked": false,
			"startBinding": {
				"elementId": "d3gCZC8w",
				"focus": 0.7731830979332134,
				"gap": 20.667896766380863
			},
			"endBinding": {
				"elementId": "at6mIXsI",
				"focus": -0.8753663775831956,
				"gap": 7.1377998319753715
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					-211.05253246457164,
					45.91811236392874
				],
				[
					-418.4261873887879,
					139.01721177940897
				]
			]
		},
		{
			"type": "text",
			"version": 98,
			"versionNonce": 194804100,
			"isDeleted": false,
			"id": "r52G7FQ0",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -309.4189687594894,
			"y": 434.17346047235617,
			"strokeColor": "#862e9c",
			"backgroundColor": "transparent",
			"width": 119,
			"height": 26,
			"seed": 475067640,
			"groupIds": [],
			"roundness": null,
			"boundElements": [],
			"updated": 1678668507307,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 1,
			"text": "Converts to",
			"rawText": "Converts to",
			"baseline": 18,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "u5BcXl0a-WOWzToy5kvaE",
			"originalText": "Converts to"
		},
		{
			"type": "text",
			"version": 320,
			"versionNonce": 1015086956,
			"isDeleted": false,
			"id": "WjoHLH6t",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -321.7343617821273,
			"y": 807.3762543862856,
			"strokeColor": "#c92a2a",
			"backgroundColor": "transparent",
			"width": 381,
			"height": 77,
			"seed": 402738168,
			"groupIds": [],
			"roundness": null,
			"boundElements": [
				{
					"id": "IHWjYVL0rxiUgaikgJR_7",
					"type": "arrow"
				}
			],
			"updated": 1678277234494,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 1,
			"text": "TaskAndChildMap\n- task: Task\n- child_map: HashMap<i64, Vec<Task>>",
			"rawText": "TaskAndChildMap\n- task: Task\n- child_map: HashMap<i64, Vec<Task>>",
			"baseline": 69,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "TaskAndChildMap\n- task: Task\n- child_map: HashMap<i64, Vec<Task>>"
		},
		{
			"type": "arrow",
			"version": 961,
			"versionNonce": 1356484332,
			"isDeleted": false,
			"id": "IHWjYVL0rxiUgaikgJR_7",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 25.04020407503718,
			"y": 795.8961796277322,
			"strokeColor": "#862e9c",
			"backgroundColor": "transparent",
			"width": 39.06321250931015,
			"height": 251.92145671496883,
			"seed": 1707824776,
			"groupIds": [],
			"roundness": {
				"type": 2
			},
			"boundElements": [
				{
					"type": "text",
					"id": "CDMwG6G1"
				}
			],
			"updated": 1678277235011,
			"link": null,
			"locked": false,
			"startBinding": {
				"elementId": "WjoHLH6t",
				"focus": 0.7573533424852245,
				"gap": 11.480074758553428
			},
			"endBinding": {
				"elementId": "d3gCZC8w",
				"focus": 0.2128030208216231,
				"gap": 20.469811447097072
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					39.06321250931015,
					-251.92145671496883
				]
			]
		},
		{
			"type": "text",
			"version": 212,
			"versionNonce": 1705300156,
			"isDeleted": false,
			"id": "CDMwG6G1",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -14.928189670307745,
			"y": 656.9354512702478,
			"strokeColor": "#862e9c",
			"backgroundColor": "transparent",
			"width": 119,
			"height": 26,
			"seed": 456516856,
			"groupIds": [],
			"roundness": null,
			"boundElements": [],
			"updated": 1678668507308,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 1,
			"text": "Converts to",
			"rawText": "Converts to",
			"baseline": 18,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "IHWjYVL0rxiUgaikgJR_7",
			"originalText": "Converts to"
		},
		{
			"type": "text",
			"version": 535,
			"versionNonce": 197676804,
			"isDeleted": false,
			"id": "Wq2arYdN",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -1085.129521003844,
			"y": 1006.8693275922544,
			"strokeColor": "#c92a2a",
			"backgroundColor": "transparent",
			"width": 395,
			"height": 128,
			"seed": 511282568,
			"groupIds": [],
			"roundness": null,
			"boundElements": [
				{
					"id": "6l4VMXooCqOIm0JRpQ-0B",
					"type": "arrow"
				},
				{
					"id": "u_vFkW51Qevt7zFYejW7G",
					"type": "arrow"
				}
			],
			"updated": 1678669803102,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 1,
			"text": "FlatTaskTreeElement\n- level: integer (usize)\n- last_under_parent: bool\n- task: Task\n- parent_ids: list of numbers (Vec<i64>)",
			"rawText": "FlatTaskTreeElement\n- level: integer (usize)\n- last_under_parent: bool\n- task: Task\n- parent_ids: list of numbers (Vec<i64>)",
			"baseline": 120,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "FlatTaskTreeElement\n- level: integer (usize)\n- last_under_parent: bool\n- task: Task\n- parent_ids: list of numbers (Vec<i64>)"
		},
		{
			"type": "text",
			"version": 223,
			"versionNonce": 698846676,
			"isDeleted": false,
			"id": "RnuPFWhX",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 520.1395808133703,
			"y": 849.1649722190549,
			"strokeColor": "#087f5b",
			"backgroundColor": "transparent",
			"width": 285,
			"height": 51,
			"seed": 594701448,
			"groupIds": [],
			"roundness": null,
			"boundElements": [
				{
					"id": "S64yj6DFySjhHgTarPcDF",
					"type": "arrow"
				}
			],
			"updated": 1678277234494,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 1,
			"text": "Database\n- connection: SqliteConnection",
			"rawText": "Database\n- connection: SqliteConnection",
			"baseline": 43,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Database\n- connection: SqliteConnection"
		},
		{
			"type": "text",
			"version": 207,
			"versionNonce": 1567202620,
			"isDeleted": false,
			"id": "LeuUdeRo",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 234.07403584736244,
			"y": 654.6590324411076,
			"strokeColor": "#c92a2a",
			"backgroundColor": "transparent",
			"width": 395,
			"height": 102,
			"seed": 1607477640,
			"groupIds": [],
			"roundness": null,
			"boundElements": [
				{
					"id": "u_vFkW51Qevt7zFYejW7G",
					"type": "arrow"
				}
			],
			"updated": 1678669858569,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 1,
			"text": "TaskTreeElement\n- last_under_parent: bool\n- task_tree: TaskTree\n- parent_ids: list of numbers (Vec<i64>)",
			"rawText": "TaskTreeElement\n- last_under_parent: bool\n- task_tree: TaskTree\n- parent_ids: list of numbers (Vec<i64>)",
			"baseline": 95,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "TaskTreeElement\n- last_under_parent: bool\n- task_tree: TaskTree\n- parent_ids: list of numbers (Vec<i64>)"
		},
		{
			"type": "rectangle",
			"version": 272,
			"versionNonce": 1082256492,
			"isDeleted": false,
			"id": "n6vgrybDzMmyXNhqo-Hwb",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -1155.3145096536853,
			"y": -204.2998225251592,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 264.5409763007919,
			"height": 303.7152972353551,
			"seed": 1370273528,
			"groupIds": [],
			"roundness": {
				"type": 3
			},
			"boundElements": [],
			"updated": 1678277571450,
			"link": null,
			"locked": false
		},
		{
			"type": "text",
			"version": 151,
			"versionNonce": 1915904084,
			"isDeleted": false,
			"id": "wJsr7gAz",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -1108.3656363610771,
			"y": -138.61388362209078,
			"strokeColor": "#087f5b",
			"backgroundColor": "transparent",
			"width": 183,
			"height": 26,
			"seed": 1234808968,
			"groupIds": [],
			"roundness": null,
			"boundElements": [],
			"updated": 1678277571450,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 1,
			"text": "Public struct/enum",
			"rawText": "Public struct/enum",
			"baseline": 18,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Public struct/enum"
		},
		{
			"type": "text",
			"version": 197,
			"versionNonce": 1222737644,
			"isDeleted": false,
			"id": "P4N3Hw0R",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -1106.4666162648887,
			"y": -109.22548808026573,
			"strokeColor": "#c92a2a",
			"backgroundColor": "transparent",
			"width": 201,
			"height": 26,
			"seed": 1935248008,
			"groupIds": [],
			"roundness": null,
			"boundElements": [],
			"updated": 1678277571450,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 1,
			"text": "Private struct/enum",
			"rawText": "Private struct/enum",
			"baseline": 18,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Private struct/enum"
		},
		{
			"type": "text",
			"version": 289,
			"versionNonce": 1328231892,
			"isDeleted": false,
			"id": "zQBQIePr",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -1111.8199375281492,
			"y": -15.260866738203504,
			"strokeColor": "#862e9c",
			"backgroundColor": "transparent",
			"width": 200,
			"height": 26,
			"seed": 1606808824,
			"groupIds": [],
			"roundness": null,
			"boundElements": [],
			"updated": 1678277571450,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 1,
			"text": "Converts to/returns",
			"rawText": "Converts to/returns",
			"baseline": 18,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Converts to/returns"
		},
		{
			"type": "text",
			"version": 289,
			"versionNonce": 1957347692,
			"isDeleted": false,
			"id": "CE7Gm91d",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -1111.099561720609,
			"y": 13.55416556339685,
			"strokeColor": "#1864ab",
			"backgroundColor": "transparent",
			"width": 83,
			"height": 26,
			"seed": 1823796872,
			"groupIds": [],
			"roundness": null,
			"boundElements": [],
			"updated": 1678277571450,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 1,
			"text": "Contains",
			"rawText": "Contains",
			"baseline": 18,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Contains"
		},
		{
			"type": "line",
			"version": 222,
			"versionNonce": 292379476,
			"isDeleted": false,
			"id": "RZ6To8pZYjg_dJ7k17e5w",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -1110.9603626450407,
			"y": -24.97149488361714,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 157.76230185126195,
			"height": 5.763006460320071,
			"seed": 337540344,
			"groupIds": [],
			"roundness": {
				"type": 2
			},
			"boundElements": [],
			"updated": 1678277571450,
			"link": null,
			"locked": false,
			"startBinding": null,
			"endBinding": null,
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": null,
			"points": [
				[
					0,
					0
				],
				[
					157.76230185126195,
					5.763006460320071
				]
			]
		},
		{
			"type": "text",
			"version": 154,
			"versionNonce": 187151340,
			"isDeleted": false,
			"id": "8YJ6NXjp",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -1136.6137455441694,
			"y": -193.05415193989631,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 60,
			"height": 45,
			"seed": 1149990792,
			"groupIds": [],
			"roundness": null,
			"boundElements": [],
			"updated": 1678277571450,
			"link": null,
			"locked": false,
			"fontSize": 36,
			"fontFamily": 1,
			"text": "Key",
			"rawText": "Key",
			"baseline": 32,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Key"
		},
		{
			"type": "text",
			"version": 375,
			"versionNonce": 1666109652,
			"isDeleted": false,
			"id": "LB33Ve4e",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -1112.50635981957,
			"y": 66.61390661707827,
			"strokeColor": "#d9480f",
			"backgroundColor": "transparent",
			"width": 77,
			"height": 26,
			"seed": 1257798904,
			"groupIds": [],
			"roundness": null,
			"boundElements": [],
			"updated": 1678277571450,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 1,
			"text": "Returns",
			"rawText": "Returns",
			"baseline": 18,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Returns"
		},
		{
			"type": "text",
			"version": 156,
			"versionNonce": 992607212,
			"isDeleted": false,
			"id": "PtJhFDr8",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 1133.3286150056083,
			"y": 644.5740658845718,
			"strokeColor": "#087f5b",
			"backgroundColor": "transparent",
			"width": 224,
			"height": 26,
			"seed": 300203400,
			"groupIds": [],
			"roundness": null,
			"boundElements": [
				{
					"id": "Xfvhp5g0ckLe6HT_Yexgm",
					"type": "arrow"
				},
				{
					"id": "qMtsRS4eVaFsi0v4fxKHX",
					"type": "arrow"
				},
				{
					"id": "Sbt69tD1FgK9h9udKyQZK",
					"type": "arrow"
				},
				{
					"id": "_e1UoabcuehBHlX-01etu",
					"type": "arrow"
				}
			],
			"updated": 1678277490349,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 1,
			"text": "DisplayingTasksStates",
			"rawText": "DisplayingTasksStates",
			"baseline": 18,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "DisplayingTasksStates"
		},
		{
			"type": "text",
			"version": 284,
			"versionNonce": 1971315668,
			"isDeleted": false,
			"id": "QmXhgzmL",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 1544.0926505109915,
			"y": 1214.5489026030516,
			"strokeColor": "#087f5b",
			"backgroundColor": "transparent",
			"width": 307,
			"height": 26,
			"seed": 389654520,
			"groupIds": [],
			"roundness": null,
			"boundElements": [
				{
					"id": "00ghG6WUV3JFsz0iClWmg",
					"type": "arrow"
				},
				{
					"id": "m1H_LcxwO1KB5QzWULMXM",
					"type": "arrow"
				},
				{
					"id": "zip_n17Wya6KS_aNXi8n3",
					"type": "arrow"
				}
			],
			"updated": 1678277490349,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 1,
			"text": "DisplayingTaskFullscreenStates",
			"rawText": "DisplayingTaskFullscreenStates",
			"baseline": 18,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "DisplayingTaskFullscreenStates"
		},
		{
			"type": "text",
			"version": 361,
			"versionNonce": 1120927444,
			"isDeleted": false,
			"id": "zWxuVD5h",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 1350.7451597950408,
			"y": 962.0088825269285,
			"strokeColor": "#a61e4d",
			"backgroundColor": "transparent",
			"width": 443,
			"height": 51,
			"seed": 2121458568,
			"groupIds": [],
			"roundness": null,
			"boundElements": [
				{
					"id": "EBoZ0ZyhdWPeA-adq7UCP",
					"type": "arrow"
				},
				{
					"id": "LStm7s7mZ67w7ffwpmPqN",
					"type": "arrow"
				}
			],
			"updated": 1678277490349,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 1,
			"text": "StateData\n- get_command_palette_text(self) -> string",
			"rawText": "StateData\n- get_command_palette_text(self) -> string",
			"baseline": 43,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "StateData\n- get_command_palette_text(self) -> string"
		},
		{
			"type": "text",
			"version": 401,
			"versionNonce": 1516394092,
			"isDeleted": false,
			"id": "QqxFk2Pt",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -1111.5571130612548,
			"y": 41.1727939572412,
			"strokeColor": "#0b7285",
			"backgroundColor": "transparent",
			"width": 171,
			"height": 26,
			"seed": 1820522488,
			"groupIds": [],
			"roundness": null,
			"boundElements": [],
			"updated": 1678277571450,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 1,
			"text": "Has enum variant",
			"rawText": "Has enum variant",
			"baseline": 18,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Has enum variant"
		},
		{
			"type": "text",
			"version": 446,
			"versionNonce": 879072852,
			"isDeleted": false,
			"id": "NqY4IODJ",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -1107.9412156458748,
			"y": -82.81168287551577,
			"strokeColor": "#0b7285",
			"backgroundColor": "transparent",
			"width": 129,
			"height": 26,
			"seed": 1069772536,
			"groupIds": [],
			"roundness": null,
			"boundElements": [],
			"updated": 1678277571450,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 1,
			"text": "Enum variant",
			"rawText": "Enum variant",
			"baseline": 18,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Enum variant"
		},
		{
			"type": "text",
			"version": 237,
			"versionNonce": 422517484,
			"isDeleted": false,
			"id": "zuOE2Snw",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 1075.4731159784433,
			"y": 945.3396237159902,
			"strokeColor": "#0b7285",
			"backgroundColor": "transparent",
			"width": 65,
			"height": 26,
			"seed": 1570508680,
			"groupIds": [],
			"roundness": null,
			"boundElements": [
				{
					"id": "Sbt69tD1FgK9h9udKyQZK",
					"type": "arrow"
				},
				{
					"id": "00ghG6WUV3JFsz0iClWmg",
					"type": "arrow"
				}
			],
			"updated": 1678277490349,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 1,
			"text": "Normal",
			"rawText": "Normal",
			"baseline": 18,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Normal"
		},
		{
			"type": "text",
			"version": 183,
			"versionNonce": 1920139092,
			"isDeleted": false,
			"id": "u3B4U1Y6",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 1211.4973036034698,
			"y": 953.0133227046238,
			"strokeColor": "#0b7285",
			"backgroundColor": "transparent",
			"width": 69,
			"height": 26,
			"seed": 486926216,
			"groupIds": [],
			"roundness": null,
			"boundElements": [
				{
					"id": "qMtsRS4eVaFsi0v4fxKHX",
					"type": "arrow"
				},
				{
					"id": "m1H_LcxwO1KB5QzWULMXM",
					"type": "arrow"
				}
			],
			"updated": 1678277490349,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 1,
			"text": "Create",
			"rawText": "Create",
			"baseline": 18,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Create"
		},
		{
			"type": "text",
			"version": 134,
			"versionNonce": 1539666540,
			"isDeleted": false,
			"id": "Qawxw2nj",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 1406.9488561467824,
			"y": 689.9947317754833,
			"strokeColor": "#0b7285",
			"backgroundColor": "transparent",
			"width": 66,
			"height": 26,
			"seed": 1052990968,
			"groupIds": [],
			"roundness": null,
			"boundElements": [
				{
					"id": "Xfvhp5g0ckLe6HT_Yexgm",
					"type": "arrow"
				}
			],
			"updated": 1678277490349,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 1,
			"text": "Search",
			"rawText": "Search",
			"baseline": 18,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Search"
		},
		{
			"type": "arrow",
			"version": 493,
			"versionNonce": 1971814356,
			"isDeleted": false,
			"id": "Xfvhp5g0ckLe6HT_Yexgm",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 1363.3858192704593,
			"y": 671.0697175767681,
			"strokeColor": "#0b7285",
			"backgroundColor": "transparent",
			"width": 35.65605653267687,
			"height": 17.711851927586963,
			"seed": 965638392,
			"groupIds": [],
			"roundness": {
				"type": 2
			},
			"boundElements": [],
			"updated": 1678277490797,
			"link": null,
			"locked": false,
			"startBinding": {
				"elementId": "PtJhFDr8",
				"focus": -0.6552908308748454,
				"gap": 6.057204264850952
			},
			"endBinding": {
				"elementId": "Qawxw2nj",
				"focus": -0.2286769170898509,
				"gap": 7.90698034364641
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					35.65605653267687,
					17.711851927586963
				]
			]
		},
		{
			"type": "arrow",
			"version": 541,
			"versionNonce": 2041603412,
			"isDeleted": false,
			"id": "qMtsRS4eVaFsi0v4fxKHX",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 1274.883506041423,
			"y": 678.0987654500211,
			"strokeColor": "#0b7285",
			"backgroundColor": "transparent",
			"width": 28.294389444868557,
			"height": 266.77275806614523,
			"seed": 1526431480,
			"groupIds": [],
			"roundness": {
				"type": 2
			},
			"boundElements": [],
			"updated": 1678277490797,
			"link": null,
			"locked": false,
			"startBinding": {
				"elementId": "PtJhFDr8",
				"focus": -0.28047289855907065,
				"gap": 8.524699565449282
			},
			"endBinding": {
				"elementId": "u3B4U1Y6",
				"focus": -0.04459059944552767,
				"gap": 8.141799188457412
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					-28.294389444868557,
					266.77275806614523
				]
			]
		},
		{
			"type": "arrow",
			"version": 535,
			"versionNonce": 580950740,
			"isDeleted": false,
			"id": "Sbt69tD1FgK9h9udKyQZK",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 1185.1696421581214,
			"y": 683.8126985128403,
			"strokeColor": "#0b7285",
			"backgroundColor": "transparent",
			"width": 77.3932183367184,
			"height": 252.24233940212878,
			"seed": 567866616,
			"groupIds": [],
			"roundness": {
				"type": 2
			},
			"boundElements": [],
			"updated": 1678277490797,
			"link": null,
			"locked": false,
			"startBinding": {
				"elementId": "PtJhFDr8",
				"focus": 0.4485249256286121,
				"gap": 14.23863262826842
			},
			"endBinding": {
				"elementId": "zuOE2Snw",
				"focus": -0.18936586366042835,
				"gap": 9.284585801021194
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					-77.3932183367184,
					252.24233940212878
				]
			]
		},
		{
			"type": "arrow",
			"version": 753,
			"versionNonce": 2062426196,
			"isDeleted": false,
			"id": "00ghG6WUV3JFsz0iClWmg",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 1548.3050689461757,
			"y": 1202.2618663613039,
			"strokeColor": "#0b7285",
			"backgroundColor": "transparent",
			"width": 417.97389349664365,
			"height": 227.35208361916477,
			"seed": 2144987640,
			"groupIds": [],
			"roundness": {
				"type": 2
			},
			"boundElements": [],
			"updated": 1678277490797,
			"link": null,
			"locked": false,
			"startBinding": {
				"elementId": "QmXhgzmL",
				"focus": -0.5877023219990075,
				"gap": 12.287036241747728
			},
			"endBinding": {
				"elementId": "zuOE2Snw",
				"focus": 0.16265988765573075,
				"gap": 4.570159026148872
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					-417.97389349664365,
					-227.35208361916477
				]
			]
		},
		{
			"type": "arrow",
			"version": 760,
			"versionNonce": 1248785876,
			"isDeleted": false,
			"id": "m1H_LcxwO1KB5QzWULMXM",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 1676.2816191209863,
			"y": 1203.4046529738678,
			"strokeColor": "#0b7285",
			"backgroundColor": "transparent",
			"width": 391.4347397947927,
			"height": 214.8246492438789,
			"seed": 537303032,
			"groupIds": [],
			"roundness": {
				"type": 2
			},
			"boundElements": [],
			"updated": 1678277490797,
			"link": null,
			"locked": false,
			"startBinding": {
				"elementId": "QmXhgzmL",
				"focus": 0.12350749689817583,
				"gap": 11.144249629183832
			},
			"endBinding": {
				"elementId": "u3B4U1Y6",
				"focus": 0.05552929519221349,
				"gap": 10.566681025365142
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					-391.4347397947927,
					-214.8246492438789
				]
			]
		},
		{
			"type": "text",
			"version": 495,
			"versionNonce": 444918484,
			"isDeleted": false,
			"id": "EgIEN4xp",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 1524.7654189824234,
			"y": 612.1986301400642,
			"strokeColor": "#087f5b",
			"backgroundColor": "transparent",
			"width": 470,
			"height": 102,
			"seed": 2143216376,
			"groupIds": [],
			"roundness": null,
			"boundElements": [
				{
					"id": "EBoZ0ZyhdWPeA-adq7UCP",
					"type": "arrow"
				},
				{
					"id": "j-dDvwpk1xOFGlR-dAOZM",
					"type": "arrow"
				}
			],
			"updated": 1678277490349,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 1,
			"text": "DisplayingTasksData\n- selected_task: integer or None (Option<i64>)\n- command_palette_text: string\n- search_string: string or None (Option<String>)",
			"rawText": "DisplayingTasksData\n- selected_task: integer or None (Option<i64>)\n- command_palette_text: string\n- search_string: string or None (Option<String>)",
			"baseline": 95,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "DisplayingTasksData\n- selected_task: integer or None (Option<i64>)\n- command_palette_text: string\n- search_string: string or None (Option<String>)"
		},
		{
			"type": "text",
			"version": 428,
			"versionNonce": 561278700,
			"isDeleted": false,
			"id": "0SO3X8cc",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 2125.5268855974023,
			"y": 782.4906825589609,
			"strokeColor": "#087f5b",
			"backgroundColor": "transparent",
			"width": 464,
			"height": 102,
			"seed": 242803336,
			"groupIds": [],
			"roundness": null,
			"boundElements": [
				{
					"id": "LStm7s7mZ67w7ffwpmPqN",
					"type": "arrow"
				},
				{
					"id": "6x23MTWwvp3U-Jmucc7zV",
					"type": "arrow"
				}
			],
			"updated": 1678277490349,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 1,
			"text": "DisplayingTaskFullscreenData\n- command_palette_text: string\n- task_id: integer (i64)\n- selected_task: integer or None (Option<i64>)",
			"rawText": "DisplayingTaskFullscreenData\n- command_palette_text: string\n- task_id: integer (i64)\n- selected_task: integer or None (Option<i64>)",
			"baseline": 95,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "DisplayingTaskFullscreenData\n- command_palette_text: string\n- task_id: integer (i64)\n- selected_task: integer or None (Option<i64>)"
		},
		{
			"type": "arrow",
			"version": 351,
			"versionNonce": 1553279188,
			"isDeleted": false,
			"id": "p5CnCuB8uLtuCV-EpFbv7",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 197.13616283160823,
			"y": 474.99824971626396,
			"strokeColor": "#1864ab",
			"backgroundColor": "transparent",
			"width": 138.05577925738373,
			"height": 100.88691561116505,
			"seed": 474438659,
			"groupIds": [],
			"roundness": {
				"type": 2
			},
			"boundElements": [],
			"updated": 1678277234494,
			"link": null,
			"locked": false,
			"startBinding": null,
			"endBinding": null,
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					29.204107150600464,
					-100.88691561116505
				],
				[
					-108.85167210678327,
					-95.04609418104496
				]
			]
		},
		{
			"type": "arrow",
			"version": 179,
			"versionNonce": 2078762452,
			"isDeleted": false,
			"id": "RktxA5opmJJhIFghb8vsk",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -317.2906639158848,
			"y": 843.0204294778652,
			"strokeColor": "#1864ab",
			"backgroundColor": "transparent",
			"width": 135.89338227537365,
			"height": 149.69505391271628,
			"seed": 2059475075,
			"groupIds": [],
			"roundness": {
				"type": 2
			},
			"boundElements": [],
			"updated": 1678277235012,
			"link": null,
			"locked": false,
			"startBinding": null,
			"endBinding": {
				"elementId": "at6mIXsI",
				"focus": 0.8299348215829015,
				"gap": 20.915015845337052
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					-135.89338227537365,
					-149.69505391271628
				]
			]
		},
		{
			"type": "arrow",
			"version": 147,
			"versionNonce": 621384044,
			"isDeleted": false,
			"id": "wMRxyjqS8cRGSGiUgoPU0",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 5.456118988127741,
			"y": 853.6370999681287,
			"strokeColor": "#1864ab",
			"backgroundColor": "transparent",
			"width": 280.28010094295826,
			"height": 169.86672784421705,
			"seed": 493361357,
			"groupIds": [],
			"roundness": {
				"type": 2
			},
			"boundElements": [],
			"updated": 1678277235012,
			"link": null,
			"locked": false,
			"startBinding": null,
			"endBinding": {
				"elementId": "at6mIXsI",
				"focus": 0.2514889378603219,
				"gap": 11.360012404099848
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					-280.28010094295826,
					-169.86672784421705
				]
			]
		},
		{
			"type": "text",
			"version": 165,
			"versionNonce": 241881324,
			"isDeleted": false,
			"id": "33OCaumQ",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -175.24221337347012,
			"y": 724.1861131528369,
			"strokeColor": "#1864ab",
			"backgroundColor": "transparent",
			"width": 83,
			"height": 26,
			"seed": 854877613,
			"groupIds": [],
			"roundness": null,
			"boundElements": [],
			"updated": 1678277234494,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 1,
			"text": "Contains",
			"rawText": "Contains",
			"baseline": 18,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Contains"
		},
		{
			"type": "text",
			"version": 206,
			"versionNonce": 2132280276,
			"isDeleted": false,
			"id": "wUTFce3s",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -388.17060826671366,
			"y": 745.1044552804432,
			"strokeColor": "#1864ab",
			"backgroundColor": "transparent",
			"width": 83,
			"height": 26,
			"seed": 1582480483,
			"groupIds": [],
			"roundness": null,
			"boundElements": [],
			"updated": 1678277234494,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 1,
			"text": "Contains",
			"rawText": "Contains",
			"baseline": 18,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Contains"
		},
		{
			"type": "text",
			"version": 209,
			"versionNonce": 557437804,
			"isDeleted": false,
			"id": "WvJMv1N7",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 162.8345901779656,
			"y": 345.91764484653294,
			"strokeColor": "#1864ab",
			"backgroundColor": "transparent",
			"width": 83,
			"height": 26,
			"seed": 113247907,
			"groupIds": [],
			"roundness": null,
			"boundElements": [],
			"updated": 1678277234494,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 1,
			"text": "Contains",
			"rawText": "Contains",
			"baseline": 18,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Contains"
		},
		{
			"type": "text",
			"version": 273,
			"versionNonce": 110127444,
			"isDeleted": false,
			"id": "sf1ValtK",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -907.2674859663903,
			"y": 759.7768323715172,
			"strokeColor": "#c92a2a",
			"backgroundColor": "transparent",
			"width": 252,
			"height": 102,
			"seed": 1072663853,
			"groupIds": [],
			"roundness": null,
			"boundElements": [
				{
					"id": "B0BFtJdH2cKWQjK5JtiKr",
					"type": "arrow"
				}
			],
			"updated": 1678277234494,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 1,
			"text": "TaskAndChildTrees\n- task: Task\n- children: Vec<TaskTree>\n- level: integer (usize)",
			"rawText": "TaskAndChildTrees\n- task: Task\n- children: Vec<TaskTree>\n- level: integer (usize)",
			"baseline": 95,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "TaskAndChildTrees\n- task: Task\n- children: Vec<TaskTree>\n- level: integer (usize)"
		},
		{
			"type": "arrow",
			"version": 244,
			"versionNonce": 925076308,
			"isDeleted": false,
			"id": "d-2h48D70hbF0nH2B-U4d",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -763.0329773988824,
			"y": 795.3185085971761,
			"strokeColor": "#1864ab",
			"backgroundColor": "transparent",
			"width": 257.9850929134048,
			"height": 104.04337080458299,
			"seed": 2138548195,
			"groupIds": [],
			"roundness": {
				"type": 2
			},
			"boundElements": [],
			"updated": 1678277235012,
			"link": null,
			"locked": false,
			"startBinding": null,
			"endBinding": {
				"elementId": "at6mIXsI",
				"focus": 0.6889409288119193,
				"gap": 18.86477807278129
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					217.6417450504032,
					-4.246668196105475
				],
				[
					257.9850929134048,
					-104.04337080458299
				]
			]
		},
		{
			"type": "arrow",
			"version": 265,
			"versionNonce": 1730970604,
			"isDeleted": false,
			"id": "0ME6DSXRFKxz-5KrTI44C",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -666.9272458777425,
			"y": 831.916825403058,
			"strokeColor": "#1864ab",
			"backgroundColor": "transparent",
			"width": 816.4219607012685,
			"height": 514.9085187777831,
			"seed": 1570387331,
			"groupIds": [],
			"roundness": {
				"type": 2
			},
			"boundElements": [],
			"updated": 1678277235013,
			"link": null,
			"locked": false,
			"startBinding": null,
			"endBinding": {
				"elementId": "d3gCZC8w",
				"focus": -0.40989832616743643,
				"gap": 7.96013906293274
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					711.3169228476592,
					214.45674390332408
				],
				[
					816.4219607012685,
					-300.45177487445903
				]
			]
		},
		{
			"type": "text",
			"version": 245,
			"versionNonce": 178070612,
			"isDeleted": false,
			"id": "tsCFpVnY",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -611.2538773673177,
			"y": 797.1218173735045,
			"strokeColor": "#1864ab",
			"backgroundColor": "transparent",
			"width": 83,
			"height": 26,
			"seed": 2016711491,
			"groupIds": [],
			"roundness": null,
			"boundElements": [],
			"updated": 1678277234494,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 1,
			"text": "Contains",
			"rawText": "Contains",
			"baseline": 18,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Contains"
		},
		{
			"type": "text",
			"version": 328,
			"versionNonce": 1416952556,
			"isDeleted": false,
			"id": "qNKQJK9t",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -37.08194857271258,
			"y": 1054.5078990032243,
			"strokeColor": "#1864ab",
			"backgroundColor": "transparent",
			"width": 83,
			"height": 26,
			"seed": 411315523,
			"groupIds": [],
			"roundness": null,
			"boundElements": [],
			"updated": 1678277234495,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 1,
			"text": "Contains",
			"rawText": "Contains",
			"baseline": 18,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Contains"
		},
		{
			"type": "arrow",
			"version": 1213,
			"versionNonce": 2102208108,
			"isDeleted": false,
			"id": "B0BFtJdH2cKWQjK5JtiKr",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -820.1833331357071,
			"y": 749.2625022693258,
			"strokeColor": "#862e9c",
			"backgroundColor": "transparent",
			"width": 788.1841388245499,
			"height": 364.5598866412374,
			"seed": 911623821,
			"groupIds": [],
			"roundness": {
				"type": 2
			},
			"boundElements": [
				{
					"type": "text",
					"id": "kccUAPVn"
				}
			],
			"updated": 1678277235013,
			"link": null,
			"locked": false,
			"startBinding": {
				"elementId": "sf1ValtK",
				"focus": -0.44454183686299376,
				"gap": 10.51433010219148
			},
			"endBinding": {
				"elementId": "d3gCZC8w",
				"focus": 0.8940320511999494,
				"gap": 13.800654782620313
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					125.3589184235284,
					-285.37569188672546
				],
				[
					788.1841388245499,
					-364.5598866412374
				]
			]
		},
		{
			"type": "text",
			"version": 255,
			"versionNonce": 1348118788,
			"isDeleted": false,
			"id": "kccUAPVn",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -754.3244147121787,
			"y": 450.8868103826003,
			"strokeColor": "#862e9c",
			"backgroundColor": "transparent",
			"width": 119,
			"height": 26,
			"seed": 906032323,
			"groupIds": [],
			"roundness": null,
			"boundElements": [],
			"updated": 1678668507314,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 1,
			"text": "Converts to",
			"rawText": "Converts to",
			"baseline": 18,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "B0BFtJdH2cKWQjK5JtiKr",
			"originalText": "Converts to"
		},
		{
			"type": "arrow",
			"version": 3202,
			"versionNonce": 642762324,
			"isDeleted": false,
			"id": "ImN0tduTl9oNB4c74yRdv",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -451.31184598072156,
			"y": 556.8569318131176,
			"strokeColor": "#862e9c",
			"backgroundColor": "transparent",
			"width": 416.4942108923934,
			"height": 146.9400594359263,
			"seed": 1008213901,
			"groupIds": [],
			"roundness": {
				"type": 2
			},
			"boundElements": [
				{
					"type": "text",
					"id": "mAF1EAmZ"
				}
			],
			"updated": 1678277235013,
			"link": null,
			"locked": false,
			"startBinding": null,
			"endBinding": {
				"elementId": "d3gCZC8w",
				"focus": 0.8219713774213081,
				"gap": 16.61909555979122
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					259.18255168332183,
					-54.25728150216373
				],
				[
					416.4942108923934,
					-146.9400594359263
				]
			]
		},
		{
			"type": "text",
			"version": 124,
			"versionNonce": 1992513852,
			"isDeleted": false,
			"id": "mAF1EAmZ",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -291.1292942973997,
			"y": 489.5996503109539,
			"strokeColor": "#862e9c",
			"backgroundColor": "transparent",
			"width": 198,
			"height": 26,
			"seed": 1218784195,
			"groupIds": [],
			"roundness": null,
			"boundElements": [],
			"updated": 1678668507314,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 1,
			"text": "Vec<T> Converts to",
			"rawText": "Vec<T> Converts to",
			"baseline": 18,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "ImN0tduTl9oNB4c74yRdv",
			"originalText": "Vec<T> Converts to"
		},
		{
			"type": "arrow",
			"version": 738,
			"versionNonce": 2083879148,
			"isDeleted": false,
			"id": "etnjz-sQrz956IekQSvBs",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 480.9371570005261,
			"y": 721.2458884336684,
			"strokeColor": "#1864ab",
			"backgroundColor": "transparent",
			"width": 374.32581548437923,
			"height": 223.08921058793294,
			"seed": 1884662691,
			"groupIds": [],
			"roundness": {
				"type": 2
			},
			"boundElements": [],
			"updated": 1678277235013,
			"link": null,
			"locked": false,
			"startBinding": null,
			"endBinding": {
				"elementId": "d3gCZC8w",
				"focus": 0.21791539233860135,
				"gap": 12.289553644127238
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					140.47967259944346,
					-148.1409228565642
				],
				[
					-233.84614288493577,
					-223.08921058793294
				]
			]
		},
		{
			"type": "text",
			"version": 249,
			"versionNonce": 1113018988,
			"isDeleted": false,
			"id": "rSPCLYko",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 469.58211805758503,
			"y": 542.2344877787782,
			"strokeColor": "#1864ab",
			"backgroundColor": "transparent",
			"width": 83,
			"height": 26,
			"seed": 1880927821,
			"groupIds": [],
			"roundness": null,
			"boundElements": [],
			"updated": 1678277234495,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 1,
			"text": "Contains",
			"rawText": "Contains",
			"baseline": 18,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Contains"
		},
		{
			"type": "arrow",
			"version": 1916,
			"versionNonce": 787157820,
			"isDeleted": false,
			"id": "6l4VMXooCqOIm0JRpQ-0B",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -26.17327613966802,
			"y": 366.8885469359064,
			"strokeColor": "#862e9c",
			"backgroundColor": "transparent",
			"width": 1013.0275591762851,
			"height": 617.4919855092021,
			"seed": 522585485,
			"groupIds": [],
			"roundness": {
				"type": 2
			},
			"boundElements": [
				{
					"type": "text",
					"id": "ZqIaRW5t"
				}
			],
			"updated": 1678669803102,
			"link": null,
			"locked": false,
			"startBinding": {
				"elementId": "d3gCZC8w",
				"focus": 1.0854076977431828,
				"gap": 7.974736611131107
			},
			"endBinding": {
				"elementId": "Wq2arYdN",
				"focus": -0.8000810479822213,
				"gap": 22.488795147145993
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					-912.6594805988518,
					67.99364131829121
				],
				[
					-1013.0275591762851,
					617.4919855092021
				]
			]
		},
		{
			"type": "text",
			"version": 326,
			"versionNonce": 1286006916,
			"isDeleted": false,
			"id": "ZqIaRW5t",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -1037.83275673852,
			"y": 421.8821882541976,
			"strokeColor": "#862e9c",
			"backgroundColor": "transparent",
			"width": 198,
			"height": 26,
			"seed": 1381017027,
			"groupIds": [],
			"roundness": null,
			"boundElements": [],
			"updated": 1678668507315,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 1,
			"text": "Converts to Vec<T>",
			"rawText": "Converts to Vec<T>",
			"baseline": 18,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "6l4VMXooCqOIm0JRpQ-0B",
			"originalText": "Converts to Vec<T>"
		},
		{
			"type": "arrow",
			"version": 2204,
			"versionNonce": 1031201924,
			"isDeleted": false,
			"id": "u_vFkW51Qevt7zFYejW7G",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 283.3153750089847,
			"y": 759.1506486531508,
			"strokeColor": "#862e9c",
			"backgroundColor": "transparent",
			"width": 959.841805670324,
			"height": 406.83111676654266,
			"seed": 2002610755,
			"groupIds": [],
			"roundness": {
				"type": 2
			},
			"boundElements": [
				{
					"type": "text",
					"id": "u4LLxxyf"
				}
			],
			"updated": 1678669858570,
			"link": null,
			"locked": false,
			"startBinding": {
				"elementId": "LeuUdeRo",
				"focus": 0.5700429223872542,
				"gap": 2.4916162120432546
			},
			"endBinding": {
				"elementId": "Wq2arYdN",
				"focus": 0.361237504842977,
				"gap": 13.603090342504743
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					-175.78858880644475,
					406.83111676654266
				],
				[
					-959.841805670324,
					353.9042610174521
				]
			]
		},
		{
			"type": "text",
			"version": 401,
			"versionNonce": 1677513148,
			"isDeleted": false,
			"id": "u4LLxxyf",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 8.526786202539938,
			"y": 1152.9817654196936,
			"strokeColor": "#862e9c",
			"backgroundColor": "transparent",
			"width": 198,
			"height": 26,
			"seed": 1194823533,
			"groupIds": [],
			"roundness": null,
			"boundElements": [],
			"updated": 1678668507315,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 1,
			"text": "Converts to Vec<T>",
			"rawText": "Converts to Vec<T>",
			"baseline": 18,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "u_vFkW51Qevt7zFYejW7G",
			"originalText": "Converts to Vec<T>"
		},
		{
			"type": "text",
			"version": 463,
			"versionNonce": 1596238060,
			"isDeleted": false,
			"id": "wp0aVltQ",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -1110.5314696552514,
			"y": -56.20723457987964,
			"strokeColor": "#a61e4d",
			"backgroundColor": "transparent",
			"width": 55,
			"height": 26,
			"seed": 604113539,
			"groupIds": [],
			"roundness": null,
			"boundElements": [],
			"updated": 1678277571450,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 1,
			"text": "Trait",
			"rawText": "Trait",
			"baseline": 18,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Trait"
		},
		{
			"type": "arrow",
			"version": 644,
			"versionNonce": 1849236308,
			"isDeleted": false,
			"id": "EBoZ0ZyhdWPeA-adq7UCP",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 1731.4366435378988,
			"y": 955.2474362216954,
			"strokeColor": "#a61e4d",
			"backgroundColor": "transparent",
			"width": 100.7619402056796,
			"height": 227.97381746418222,
			"seed": 1913020227,
			"groupIds": [],
			"roundness": {
				"type": 2
			},
			"boundElements": [
				{
					"type": "text",
					"id": "PosoFUFe"
				}
			],
			"updated": 1678277490798,
			"link": null,
			"locked": false,
			"startBinding": {
				"elementId": "zWxuVD5h",
				"focus": 0.6206970189730397,
				"gap": 6.7614463052331075
			},
			"endBinding": {
				"elementId": "EgIEN4xp",
				"focus": -0.393604879383525,
				"gap": 15.074988617448867
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					100.7619402056796,
					-227.97381746418222
				]
			]
		},
		{
			"type": "text",
			"version": 132,
			"versionNonce": 71251972,
			"isDeleted": false,
			"id": "PosoFUFe",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 1708.3176136407387,
			"y": 828.2605274896042,
			"strokeColor": "#a61e4d",
			"backgroundColor": "transparent",
			"width": 147,
			"height": 26,
			"seed": 110375651,
			"groupIds": [],
			"roundness": null,
			"boundElements": [],
			"updated": 1678668507316,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 1,
			"text": "Implemented by",
			"rawText": "Implemented by",
			"baseline": 18,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "EBoZ0ZyhdWPeA-adq7UCP",
			"originalText": "Implemented by"
		},
		{
			"type": "arrow",
			"version": 842,
			"versionNonce": 815960276,
			"isDeleted": false,
			"id": "LStm7s7mZ67w7ffwpmPqN",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 1801.7467488756747,
			"y": 985.7362770368513,
			"strokeColor": "#a61e4d",
			"backgroundColor": "transparent",
			"width": 316.58476341996993,
			"height": 129.85900335149807,
			"seed": 2142905091,
			"groupIds": [],
			"roundness": {
				"type": 2
			},
			"boundElements": [
				{
					"type": "text",
					"id": "befGwiuK"
				}
			],
			"updated": 1678277490798,
			"link": null,
			"locked": false,
			"startBinding": {
				"elementId": "zWxuVD5h",
				"focus": 0.7983772927642334,
				"gap": 7.0015890806339485
			},
			"endBinding": {
				"elementId": "0SO3X8cc",
				"focus": 0.5147872551551848,
				"gap": 7.195373301757627
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					316.58476341996993,
					-129.85900335149807
				]
			]
		},
		{
			"type": "text",
			"version": 181,
			"versionNonce": 1282619964,
			"isDeleted": false,
			"id": "befGwiuK",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 1886.5391305856597,
			"y": 907.8067753611023,
			"strokeColor": "#a61e4d",
			"backgroundColor": "transparent",
			"width": 147,
			"height": 26,
			"seed": 179290797,
			"groupIds": [],
			"roundness": null,
			"boundElements": [],
			"updated": 1678668507316,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 1,
			"text": "Implemented by",
			"rawText": "Implemented by",
			"baseline": 18,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "LStm7s7mZ67w7ffwpmPqN",
			"originalText": "Implemented by"
		},
		{
			"type": "text",
			"version": 352,
			"versionNonce": 276014676,
			"isDeleted": false,
			"id": "mZSIwUPj",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 1732.0889993904902,
			"y": 495.21225037553256,
			"strokeColor": "#0b7285",
			"backgroundColor": "transparent",
			"width": 77,
			"height": 26,
			"seed": 242972685,
			"groupIds": [],
			"roundness": null,
			"boundElements": [
				{
					"id": "dAKTx4V5DS3wHM3_op-rs",
					"type": "arrow"
				},
				{
					"id": "bL_petP-YHgEYg1FUDKFf",
					"type": "arrow"
				}
			],
			"updated": 1678277490349,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 1,
			"text": "Quitting",
			"rawText": "Quitting",
			"baseline": 18,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Quitting"
		},
		{
			"type": "text",
			"version": 520,
			"versionNonce": 1632877524,
			"isDeleted": false,
			"id": "EgZMdns1",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 1277.164163011253,
			"y": 499.19560657136697,
			"strokeColor": "#0b7285",
			"backgroundColor": "transparent",
			"width": 241,
			"height": 77,
			"seed": 484808131,
			"groupIds": [],
			"roundness": null,
			"boundElements": [
				{
					"id": "j-dDvwpk1xOFGlR-dAOZM",
					"type": "arrow"
				},
				{
					"id": "0-vVCQuinDljigi5GGCHA",
					"type": "arrow"
				}
			],
			"updated": 1678277490349,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 1,
			"text": "DisplayingTasks\n- DisplayingTasksStates\n- DisplayingTasksData",
			"rawText": "DisplayingTasks\n- DisplayingTasksStates\n- DisplayingTasksData",
			"baseline": 69,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "DisplayingTasks\n- DisplayingTasksStates\n- DisplayingTasksData"
		},
		{
			"type": "arrow",
			"version": 430,
			"versionNonce": 220894828,
			"isDeleted": false,
			"id": "_e1UoabcuehBHlX-01etu",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 1288.8035266302822,
			"y": 540.560959519812,
			"strokeColor": "#5f3dc4",
			"backgroundColor": "transparent",
			"width": 101.02873531955697,
			"height": 99.9185294369247,
			"seed": 1252940973,
			"groupIds": [],
			"roundness": {
				"type": 2
			},
			"boundElements": [],
			"updated": 1678277490799,
			"link": null,
			"locked": false,
			"startBinding": null,
			"endBinding": {
				"elementId": "PtJhFDr8",
				"focus": -0.5591792570487089,
				"gap": 4.094576927835192
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					-69.94297060584711,
					41.07761765740236
				],
				[
					-101.02873531955697,
					99.9185294369247
				]
			]
		},
		{
			"type": "arrow",
			"version": 425,
			"versionNonce": 249882860,
			"isDeleted": false,
			"id": "j-dDvwpk1xOFGlR-dAOZM",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 1454.7930941114919,
			"y": 576.0875477640518,
			"strokeColor": "#5f3dc4",
			"backgroundColor": "transparent",
			"width": 65.50214707531711,
			"height": 53.289882366359905,
			"seed": 1306099885,
			"groupIds": [],
			"roundness": {
				"type": 2
			},
			"boundElements": [],
			"updated": 1678277490799,
			"link": null,
			"locked": false,
			"startBinding": {
				"elementId": "EgZMdns1",
				"focus": -0.19371981243824213,
				"gap": 1.8919411926848397
			},
			"endBinding": {
				"elementId": "EgIEN4xp",
				"focus": -0.5188888888845056,
				"gap": 4.4701777956142905
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					23.31432353528237,
					32.19597059634242
				],
				[
					65.50214707531711,
					53.289882366359905
				]
			]
		},
		{
			"type": "text",
			"version": 657,
			"versionNonce": 1274982508,
			"isDeleted": false,
			"id": "h0Xl3mPV",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 2074.373234644823,
			"y": 584.8428314112564,
			"strokeColor": "#0b7285",
			"backgroundColor": "transparent",
			"width": 324,
			"height": 77,
			"seed": 983543885,
			"groupIds": [],
			"roundness": null,
			"boundElements": [
				{
					"id": "6x23MTWwvp3U-Jmucc7zV",
					"type": "arrow"
				},
				{
					"id": "zip_n17Wya6KS_aNXi8n3",
					"type": "arrow"
				},
				{
					"id": "bL_petP-YHgEYg1FUDKFf",
					"type": "arrow"
				}
			],
			"updated": 1678277490349,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 1,
			"text": "DisplayingTaskFullscreen\n- DisplayingTaskFullscreenStates\n- DisplayingTaskFullscreenData",
			"rawText": "DisplayingTaskFullscreen\n- DisplayingTaskFullscreenStates\n- DisplayingTaskFullscreenData",
			"baseline": 69,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "DisplayingTaskFullscreen\n- DisplayingTaskFullscreenStates\n- DisplayingTaskFullscreenData"
		},
		{
			"type": "arrow",
			"version": 510,
			"versionNonce": 984673132,
			"isDeleted": false,
			"id": "6x23MTWwvp3U-Jmucc7zV",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 2219.056026874051,
			"y": 669.8074061671381,
			"strokeColor": "#5f3dc4",
			"backgroundColor": "transparent",
			"width": 5.214299220390785,
			"height": 111.6832763918228,
			"seed": 1268559075,
			"groupIds": [],
			"roundness": {
				"type": 2
			},
			"boundElements": [],
			"updated": 1678277490799,
			"link": null,
			"locked": false,
			"startBinding": {
				"elementId": "h0Xl3mPV",
				"focus": 0.12196741517524425,
				"gap": 9.9645747558817
			},
			"endBinding": {
				"elementId": "0SO3X8cc",
				"focus": -0.5584986669097589,
				"gap": 1
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					5.214299220390785,
					111.6832763918228
				]
			]
		},
		{
			"type": "arrow",
			"version": 783,
			"versionNonce": 1121492460,
			"isDeleted": false,
			"id": "zip_n17Wya6KS_aNXi8n3",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 2414.8015985412285,
			"y": 624.1281692199195,
			"strokeColor": "#5f3dc4",
			"backgroundColor": "transparent",
			"width": 810.5080058546177,
			"height": 602.0822189623115,
			"seed": 1053403277,
			"groupIds": [],
			"roundness": {
				"type": 2
			},
			"boundElements": [],
			"updated": 1678277490799,
			"link": null,
			"locked": false,
			"startBinding": {
				"elementId": "h0Xl3mPV",
				"focus": -0.8900112410201804,
				"gap": 15.428363896405699
			},
			"endBinding": {
				"elementId": "QmXhgzmL",
				"focus": 0.8826794859436712,
				"gap": 11.176109981379113
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					257.97516780575984,
					272.37790045192475
				],
				[
					-552.5328380488579,
					602.0822189623115
				]
			]
		},
		{
			"type": "text",
			"version": 240,
			"versionNonce": 2032859116,
			"isDeleted": false,
			"id": "bQYDXgCY",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 1736.6708345790312,
			"y": 328.58555250098004,
			"strokeColor": "#087f5b",
			"backgroundColor": "transparent",
			"width": 71,
			"height": 26,
			"seed": 1891522691,
			"groupIds": [],
			"roundness": null,
			"boundElements": [
				{
					"id": "dAKTx4V5DS3wHM3_op-rs",
					"type": "arrow"
				},
				{
					"id": "0-vVCQuinDljigi5GGCHA",
					"type": "arrow"
				},
				{
					"id": "bL_petP-YHgEYg1FUDKFf",
					"type": "arrow"
				}
			],
			"updated": 1678277490349,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 1,
			"text": "States",
			"rawText": "States",
			"baseline": 18,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "States"
		},
		{
			"type": "arrow",
			"version": 612,
			"versionNonce": 6684780,
			"isDeleted": false,
			"id": "dAKTx4V5DS3wHM3_op-rs",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 1773.2194783962686,
			"y": 361.23886971784,
			"strokeColor": "#0b7285",
			"backgroundColor": "transparent",
			"width": 0.6044259576829063,
			"height": 125.1685625936417,
			"seed": 1027555331,
			"groupIds": [],
			"roundness": {
				"type": 2
			},
			"boundElements": [],
			"updated": 1678277490799,
			"link": null,
			"locked": false,
			"startBinding": {
				"elementId": "bQYDXgCY",
				"focus": -0.0267524151740147,
				"gap": 7.653317216859932
			},
			"endBinding": {
				"elementId": "mZSIwUPj",
				"focus": 0.08655997008664221,
				"gap": 8.804818064050892
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					0.6044259576829063,
					125.1685625936417
				]
			]
		},
		{
			"type": "arrow",
			"version": 678,
			"versionNonce": 455283436,
			"isDeleted": false,
			"id": "0-vVCQuinDljigi5GGCHA",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 1730.9398461376204,
			"y": 346.8031424091507,
			"strokeColor": "#0b7285",
			"backgroundColor": "transparent",
			"width": 275.3792611366862,
			"height": 142.5078518351728,
			"seed": 469507053,
			"groupIds": [],
			"roundness": {
				"type": 2
			},
			"boundElements": [],
			"updated": 1678277490799,
			"link": null,
			"locked": false,
			"startBinding": {
				"elementId": "bQYDXgCY",
				"focus": 0.5059519528497637,
				"gap": 5.730988441410773
			},
			"endBinding": {
				"elementId": "EgZMdns1",
				"focus": -0.17448121881091214,
				"gap": 9.884612327043442
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					-275.3792611366862,
					142.5078518351728
				]
			]
		},
		{
			"type": "arrow",
			"version": 708,
			"versionNonce": 832165228,
			"isDeleted": false,
			"id": "bL_petP-YHgEYg1FUDKFf",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 1807.5217069543828,
			"y": 367.032313190937,
			"strokeColor": "#0b7285",
			"backgroundColor": "transparent",
			"width": 266.4735276611591,
			"height": 203.19536418053144,
			"seed": 890390893,
			"groupIds": [],
			"roundness": {
				"type": 2
			},
			"boundElements": [],
			"updated": 1678277490799,
			"link": null,
			"locked": false,
			"startBinding": {
				"elementId": "bQYDXgCY",
				"focus": -0.025512091172545017,
				"gap": 13.446760689956932
			},
			"endBinding": {
				"elementId": "h0Xl3mPV",
				"focus": -0.4465903426927546,
				"gap": 14.615154039787967
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					266.4735276611591,
					203.19536418053144
				]
			]
		},
		{
			"type": "arrow",
			"version": 393,
			"versionNonce": 1119916140,
			"isDeleted": false,
			"id": "S64yj6DFySjhHgTarPcDF",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 507.2124238758345,
			"y": 872.1368951895934,
			"strokeColor": "#862e9c",
			"backgroundColor": "transparent",
			"width": 630.5599202809258,
			"height": 212.19607259931718,
			"seed": 977415916,
			"groupIds": [],
			"roundness": {
				"type": 2
			},
			"boundElements": [],
			"updated": 1678277235014,
			"link": null,
			"locked": false,
			"startBinding": {
				"elementId": "RnuPFWhX",
				"focus": -0.6898646898673725,
				"gap": 12.92715693753587
			},
			"endBinding": {
				"elementId": "at6mIXsI",
				"focus": -0.13357559198416033,
				"gap": 7.124833230476469
			},
			"lastCommittedPoint": null,
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"points": [
				[
					0,
					0
				],
				[
					-630.5599202809258,
					-212.19607259931718
				]
			]
		},
		{
			"type": "text",
			"version": 142,
			"versionNonce": 1280024892,
			"isDeleted": false,
			"id": "VIOHbXx5",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 324.16881468135773,
			"y": 865.4301771867185,
			"strokeColor": "#862e9c",
			"backgroundColor": "transparent",
			"width": 156,
			"height": 26,
			"seed": 1979759572,
			"groupIds": [],
			"roundness": null,
			"boundElements": [],
			"updated": 1678669867283,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 1,
			"text": "Returns Vec<T>",
			"rawText": "Returns Vec<T>",
			"baseline": 18,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Returns Vec<T>"
		},
		{
			"type": "rectangle",
			"version": 196,
			"versionNonce": 1461685588,
			"isDeleted": false,
			"id": "QiUwXG5dhM2DClbbmRLW4",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 920.9892693391666,
			"y": 226.13080199636306,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 1839.9088826242166,
			"height": 1150.913467717469,
			"seed": 1930573524,
			"groupIds": [],
			"roundness": {
				"type": 3
			},
			"boundElements": [],
			"updated": 1678277490349,
			"link": null,
			"locked": false
		},
		{
			"type": "text",
			"version": 217,
			"versionNonce": 1449763308,
			"isDeleted": false,
			"id": "bYJTQb5D",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": 929.1004238725193,
			"y": 178.39714706324503,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 1294,
			"height": 26,
			"seed": 785838572,
			"groupIds": [],
			"roundness": null,
			"boundElements": [],
			"updated": 1678277490349,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 1,
			"text": "UI Application state: exhaustively stores the different states the application can be in, making sure each one is handled properly",
			"rawText": "UI Application state: exhaustively stores the different states the application can be in, making sure each one is handled properly",
			"baseline": 18,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "UI Application state: exhaustively stores the different states the application can be in, making sure each one is handled properly"
		},
		{
			"type": "rectangle",
			"version": 109,
			"versionNonce": 913406444,
			"isDeleted": false,
			"id": "4PhV-DOYTFvPq9lsYB2dR",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -1183.9750547715807,
			"y": 232.93446935991062,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 2035.9329302455733,
			"height": 1152.854299872136,
			"seed": 1403757292,
			"groupIds": [],
			"roundness": {
				"type": 3
			},
			"boundElements": [],
			"updated": 1678277242227,
			"link": null,
			"locked": false
		},
		{
			"type": "text",
			"version": 226,
			"versionNonce": 961982548,
			"isDeleted": false,
			"id": "4zLr8v3O",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -1174.2708939982463,
			"y": 188.99949057590652,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 1354,
			"height": 26,
			"seed": 1055681236,
			"groupIds": [],
			"roundness": null,
			"boundElements": [],
			"updated": 1678277303558,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 1,
			"text": "Database-related structs: Store models from the database and the database connection, as well as keeping methods to access these",
			"rawText": "Database-related structs: Store models from the database and the database connection, as well as keeping methods to access these",
			"baseline": 18,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Database-related structs: Store models from the database and the database connection, as well as keeping methods to access these"
		},
		{
			"type": "text",
			"version": 277,
			"versionNonce": 2043185876,
			"isDeleted": false,
			"id": "AMvgRq9L",
			"fillStyle": "hachure",
			"strokeWidth": 1,
			"strokeStyle": "dashed",
			"roughness": 1,
			"opacity": 100,
			"angle": 0,
			"x": -819.1517247535642,
			"y": -199.16700469412973,
			"strokeColor": "#000000",
			"backgroundColor": "transparent",
			"width": 1148,
			"height": 26,
			"seed": 1787931604,
			"groupIds": [],
			"roundness": null,
			"boundElements": [],
			"updated": 1678277574633,
			"link": null,
			"locked": false,
			"fontSize": 20,
			"fontFamily": 1,
			"text": "TUI rendering uses both of these in its rendering functions, CLI is stateless but must still contact the database",
			"rawText": "TUI rendering uses both of these in its rendering functions, CLI is stateless but must still contact the database",
			"baseline": 18,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "TUI rendering uses both of these in its rendering functions, CLI is stateless but must still contact the database"
		},
		{
			"id": "nbIt0V6m",
			"type": "text",
			"x": -714.372866775769,
			"y": 1134.37337434745,
			"width": 11,
			"height": 26,
			"angle": 0,
			"strokeColor": "#0b7285",
			"backgroundColor": "#15aabf",
			"fillStyle": "hachure",
			"strokeWidth": 0.5,
			"strokeStyle": "dotted",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"roundness": null,
			"seed": 2005087492,
			"version": 3,
			"versionNonce": 383644804,
			"isDeleted": true,
			"boundElements": null,
			"updated": 1678669798626,
			"link": null,
			"locked": false,
			"text": "",
			"rawText": "",
			"fontSize": 20,
			"fontFamily": 1,
			"textAlign": "left",
			"verticalAlign": "top",
			"baseline": 18,
			"containerId": null,
			"originalText": ""
		}
	],
	"appState": {
		"theme": "dark",
		"viewBackgroundColor": "#ffffff",
		"currentItemStrokeColor": "#0b7285",
		"currentItemBackgroundColor": "#15aabf",
		"currentItemFillStyle": "hachure",
		"currentItemStrokeWidth": 0.5,
		"currentItemStrokeStyle": "dotted",
		"currentItemRoughness": 1,
		"currentItemOpacity": 100,
		"currentItemFontFamily": 1,
		"currentItemFontSize": 20,
		"currentItemTextAlign": "left",
		"currentItemStartArrowhead": null,
		"currentItemEndArrowhead": "arrow",
		"scrollX": 207.60306780172584,
		"scrollY": -215.40001065596067,
		"zoom": {
			"value": 0.8707236385345459
		},
		"currentItemRoundness": "round",
		"gridSize": null,
		"colorPalette": {},
		"currentStrokeOptions": null,
		"previousGridSize": null
	},
	"files": {}
}
```
%%