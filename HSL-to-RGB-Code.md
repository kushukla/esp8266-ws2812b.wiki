Code:

function calcY(h,s,l) //h:0-259, s=0-100, l=0-100
{
	C = 255*(1-Math.abs(2*l/100-1))*s/100;
	X = C*(1-Math.abs(h/60%2-1));
	m=l*255/100-C/2
	r = g = b = m;

	r += ( h>=0 && h<60 ) || ( h>=300 && h<360 ) ? C:
			( h>=60 && h<120 ) || ( h>=240 && h<300 ) ? X: 0;
			
	g += ( h>=60 && h<120 ) || ( h>=160 && h<180 ) ? C:
			( h>=0 && h<60 ) || ( h>=180 && h<240 ) ? X: 0;
			
	b +=  ( h>=180 && h<240 ) || ( h>=240 && h<300 ) ? C:
			( h>=160 && h<180 ) || ( h>=300 && h<360 ) ? X: 0
			
	r = Math.round(r);
	g = Math.round(g);
	b = Math.round(b);
	return {r:r,g:g,b:b};
}





