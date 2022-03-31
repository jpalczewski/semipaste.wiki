# Mutations
## deletePasteBin
### Example query
```
mutation delete($ID: ID!) {
	deletePasteBin(id: $ID) {
		ok
		error
		errorCode
	}
}

```

# Query