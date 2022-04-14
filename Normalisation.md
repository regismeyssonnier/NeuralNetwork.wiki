## 1. Normalisation

The data are **normalized** in input for _**ordered the data**_ in the space between a **better interval**. 

```python
    def BN(inp, size_in, scale, Y):
    
    	s = 0
    	for i in range(size_in):
    		s += inp[i]
    
    	s /= size_in
    
    	sx = 0
    	d = 0
    	for i in range(size_in):
    		d += (inp[i] - s)*(inp[i] - s)
    		
    	d /= size_in
    	
    	#Y = np.zeros(size_in)
    	I = 0
    	for i in range(size_in):
    		Y[I] =  ((inp[i] - s) / np.sqrt(d + 0.000001)) * scale 
    		I+=1
```

## 2. BN function

The **function** above `BN` apply a **_batch normalization_** to do the **normalization**.