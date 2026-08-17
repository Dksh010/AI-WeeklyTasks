
First, fill up the 3L jug to the top and dump all of it into the empty 4L jug. Now your 4L jug has 3 liters in it, which means it only has space for 1 more liter. Next, fill the 3L jug to the top a second time. Pour water from it into the 4L jug until that 4L jug is totally full. Because it could only fit 1 single liter, you're left holding **exactly 2 liters** in your 3L jug!

---

Start with both jugs empty
jug_4L = 0
jug_3L = 0

Step 1: Fill 3L jug and pour it into the 4L jug
jug_3L = 3
jug_4L = 3
After:
jug_3L = 0

Step 2: Fill 3L jug again
jug_3L = 3

Step 3: Top off the 4L jug (it only has room for 1 more liter)
room_in_4L = 4 - jug_4L   // equals 1L
jug_4L = jug_4L(which had 3L) + 1L      // 4L jug is now full (4L)
jug_3L = jug_3L - 1L(After pouring until 4L jug is full)       // 3L jug now has EXACTLY 2L!

Success!