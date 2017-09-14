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