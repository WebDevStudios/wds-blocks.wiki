# Block Versioning

Every time a block is saved, the output of the `save` function gets validated. If validation fails, you might see an error like this pop up:

![](https://d.pr/i/GOkTc2+)

This will typically happen if you go in and update the `save` function on a block that already exists. Since its output has been changed, it will fail validation.

# How to Implement Block Versioning

Let's say you have a block that has `attributes` settings, `edit`, and `save` functions that look like this:

![](https://d.pr/i/5yBm8P+)

After some time, you want to add another class to the `<footer>`.

Doing so could cause the error above to show. If it does, you will need to implement Block Versioning.

To do that add a `deprecated` property after the `save` function like so:
![](https://d.pr/i/zMd52b+)

Then copy the original `attributes` and `save` function (no need to copy if they aren't changing) into the `deprecated` array like so:

![](https://d.pr/i/beYWIV+)

At this point you should be able to make changes to the *regular* save function without causing any errors!