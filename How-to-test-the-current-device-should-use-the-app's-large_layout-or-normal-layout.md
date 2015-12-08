The best way to set this kind of boolean is to declare a bool resource value with an alternative resource value for different screen sizes. For example, here are two versions of the bool resource for different screen sizes:

res/values/bools.xml

    <!-- Default boolean values -->
    <resources>
        <bool name="large_layout">false</bool>
    </resources>

res/values-large/bools.xml

    <!-- Large screen boolean values -->
    <resources>
         <bool name="large_layout">true</bool>
    </resources>