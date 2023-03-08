# 1. MyCamNetwork

If you **_`push r`_** key, it detect me !!!!!! Add your own model to detect you with tensorflow !!!!!!!!

If you **_`push f`_**, it put some glass on your face !!!!!!!!!!!!!!!

Look at the code for more info !!!!!! 🤣 

Run the file mycam.py !!!!!! Made with python, openCV and tensorflow !!!!!!!!!


![glass](https://user-images.githubusercontent.com/67794100/223876074-aac23905-9642-4a18-af96-6c6e5e4cc775.png)

# 2. Create his own model

To create your own model (neural network).

Use the class MyNetwork: 

```python
    mynet = MyNetwork("regis", 180, 180, "image/copy")
    mynet.init_model(25, 0.2)
    mynet.create_model()  
    mynet.train_model(10)
    mynet.get_history()
    mynet.save_model("model/yournamemodel") 
```

# 3. Create your photo

Run **`mycam.py`**, modify a little the code if it dooesn't run like the path ...

Take your photo by pushing the **_`key p`_**, (key == 112 in the code). And train the model with it !!!

Take about ****250 photo**** of you in different angle, and **another category** of photo who is **_different of your face_**(😵‍💫 ).

Thus, you create your directory in image/yourname and the other category image/photodifferentofyou. This will be your dataset for the model.

# 4. Load the model

Uncomment this code in mynetwork.py(it is uncommented), and load the model with this code.

```python
    mynet = MyNetwork("regis", 180, 180, "image/copy")
    mynet.load_model("model/regismodel")
    mynet.predict("image/test.png")
```

# 5. Filter

Look at the Key code and try some fun filter like sobel, colored, canny, hough

# 6. Soon a game

Push **_`t key `_**and after that _****track your hand by a circle****_ who displays it. After again, push **_`g key`_**  

and try to _**catch the ball**_ or fight it by hittin' in that ball with **_`your tracked hand`_** !!!!!  

# Final

Run **_`mycam.py`_** to show that !!!!!!!!