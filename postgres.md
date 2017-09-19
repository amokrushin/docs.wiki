Fix sequence

```
select setval('events_id_seq', 18603540);
```


```
SELECT arr[i] node_a, arr[i+1] node_b
FROM (
  SELECT generate_series(1, array_upper(arr, 1)-1) AS i, arr
  FROM (SELECT ARRAY['Julio','César','de','León'] arr) t
) t

node_a	node_b
Julio	César
César	de
de	León
```

### Array to table `index`, `value`

```
SELECT ordinality id, node_id FROM unnest(array[111,222,333]) WITH ORDINALITY node_id;

id	node_id
1	111
2	222
3	333
```

#### INSERT example

```
INSERT INTO route_nodes 
SELECT ordinality id, node_id FROM unnest(array[4178701419,4178701417,4178701415,4178701414,4178701416,4178701418]) WITH ORDINALITY node_id;
```
