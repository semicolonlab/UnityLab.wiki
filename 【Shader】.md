円をアニメーションさせる
```
half4 circle(v2f i, half4 color)
{
	color = half4(1, 0, 0, 1);
	
	float dist = distance(i.texcoord.xy, float2(0.5,0.5));

	if (dist < 0.5 * (_Time.y % 1)) {
		color.a = 0;
	}	
	return color;			
}
```