I advocate for a few things to help "self-documenting" the code:
- Try to label groups of code with comments (like Adrian's //Check if player attached to opposite side of direction platform moving and where platform used to be comment). And especially comment unclear code, unfinished things, and the purposes of functions or various scopes. I like to use // Label ///////////////////////////////////////// to mark off sections of code
- Avoid abbreviations whenever you can stand it. It's definitely annoying to type stuff out all of the time, but my goodness, it makes things more clear/readable for others
- Use spacing to indicate intended grouping when you can. For example: 3*6 + 5 shows that the 3*6 part happens first. In this example, it's obvious what would happen first, but it brings clarity in complicated scenarios. And if you typed something like 3 * 6+5 that lets others know that you probably intended something besides what you wrote (it's missing parentheses around the addition)
- This one is more subjective, but I'd also recommend spacing in general when you can, as it helps parsing (at least for me!). So function(input1, xy, someValue); vs function(input1,xy,someValue);
- For readability, pull out complicated expressions into smaller sub-expressions. It's often better to write:
if(thing1 && thing2)
{
  if(thing3 < thing4)
  {
  }
}

instead of:
if(thing1 && thing2 && (thing3 < thing4))
{
}

And that applies to long math statements as well (not to mention, it often helps the complier better understand how to optimize the code)