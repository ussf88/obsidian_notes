```c#
public class MyClass{}

```

# kfjlhskj
```sql
select * from users;
```


- ### `IDisposable` vs `IAsyncDisposable`

	- **`IDisposable`** → for **synchronous** cleanup.
	    
	    - Method: `void Dispose()`.
	        
	    - Used when releasing resources is instant (e.g., closing a file or stream).
	        
	    - Used with the `using` statement.
	        
	- **`IAsyncDisposable`** → for **asynchronous** cleanup (added in C# 8).
	    
	    - Method: `ValueTask DisposeAsync()`.
	        
	    - Used when cleanup needs to `await` async operations (e.g., flushing data to disk or closing network connections).
	        
	    - Used with the `await using` statement.
	        
	        
	- **In short:**
> 	`Dispose()` → fast, synchronous cleanup.  
> 	`DisposeAsync()` → async cleanup for I/O or network-bound resources.
- 
- ref int b = ref a;
- dict with same system argument exception
![[Pasted image 20251111214654.png]]

- `{}` → creates a new empty object (so we don’t mutate the original state)
    
- `state` → copies all existing properties
    
- `{ count: state.count + 1 }` → overwrites or adds specific properties


	![[Pasted image 20251111224951.png]]