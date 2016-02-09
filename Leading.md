### Handling Leading
While working on PDF's generated using purePDF, one may come across the fact that the text starts a little below than the exact positioning. It is due to the fact that there is prefixed leading setting of 16. One can modify it, but the problem comes while deciding to what value. After searching around for some time, I came around the fact that mostly the leading should be around 1.2 times the font size.
So one can do 

    __columnText.setLeading(_font.size * 1.2);

But there are a few fonts too (which have been named as bastard fonts) who have the leading at 8/10. So the above settings might not apply perfectly.
As a workaround, I set the leading equal to the font size, which has worked for me most of the time.

    __columnText.setLeading(_font.size);

Hope it helps someone who stumbles in here.