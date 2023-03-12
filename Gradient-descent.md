## 1. Gradient descent

This **backpropagation** use the _**gradient descent**_ _on each previous_ **element** _of the previous_ **layers**.

The backprop5 calculate the **weight** for the last layer with the gradient descent according to _**all the weight of the previous weight of the previous hidden layer**_.

```python
    def backprop5(cost, W):
        
        #display_test(inputn, 2)
        
        for o in range(size_hidden):
                d = dRELU(hidden[0][o])
                #print(hidden)
                db = d #* 2 * cost[c]
                hiddenb[0][o] +=  LR * db #+ random.random()
                
                etotal = 1
                for wo in range(size_output):
                    for wi in range(size_hiddenf):
                        #print(outputw2[0][wo][wi])
                        #print(cost[wo])
                        etotal *=  (outputw2[0][wo][wi]+ random.random()*2.0) * 2.0 *cost[wo]
                #print(etotal)   
                for wo in range(size_hiddenf):
                    for wi in range(size_hidden3):
                        #print(hiddenw2[3][wo][wi] )
                        etotal *=  (hiddenw2[3][wo][wi] + random.random()*2.0)
                #print(etotal)    
                for wo in range(size_hidden3):
                    for wi in range(size_hidden2):
                        #print(hiddenw2[2][wo][wi] )
                        etotal *=  (hiddenw2[2][wo][wi] + random.random()*2.0)
                #print(etotal)   
                for wo in range(size_hidden2):
                    #print(hiddenw2[1][wo][wi] )
                    etotal *=  (hiddenw2[1][wo][o] + random.random()*2.0)
                    
                #print(etotal)
                #print(hiddenw2)
                
                
                nb = 0
                nbmax = 0
                if(size_input < 4):
                    nbmax = 1.0
                else:
                    nbmax = size_input * 0.25
                for i in range(size_input):
                    """r = random.random()
                    if (r <= 0.25) and (nb < nbmax):
                        nb += 1
                        inputn[i] = 0.0"""
                    
                    dw = inputn[i] * d * etotal # * cost[c]
                    #if W == 9:
                     #   print("--------dw:" + str(LR*dw)  + " inputn: " + str(inputn[i]) + " d: " + str(d)  + " etotal:" + str(etotal))
                    #if W == 9:
                    #    print(hiddenw[0][o,i])
                    hiddenw[0][o,i] += LR* dw 
                    #if W == 9:
                    #    print(hiddenw[0][o,i])
                        
```

## 2. Backpropagation technique

This **backpropagation technique** gives **better result**, and run **better with a fastest computer**.

## 3. Best Backpropagation

This the best backpropagation that i found. The fastest way to calculate that 👍 

```python
    def backward_youtube(self, batch_sz):

        reg = 0.01 * (np.sum(np.square(self.layer1w)) + np.sum(np.square(self.layerow))) / (2*batch_sz)
       
        error = (self.cost / batch_sz) + reg
        self.layerob -= self.LR * error
        dw = np.outer(error, self.layer1).T + 0.01 * self.layerow
        adam = Adam(learning_rate = self.LR)
        self.layerow = adam.update(self.layerow, dw)

        error = np.dot(self.layerow, error) * self.dleaky_relu(self.layer1)
        self.layer1b -= self.LR * error
        dw2 = np.outer(error, self.input).T+ 0.01 * self.layer1w
        adam = Adam(learning_rate = self.LR)
        self.layer1w = adam.update(self.layer1w, dw2)

        self.cost = np.array([0.0, 0.0, 0.0, 0.0])
```

