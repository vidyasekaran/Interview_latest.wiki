JWT

https://www.youtube.com/watch?v=926mknSW9Lo

1. open standard
2. used to securly exchange data between 2 services or user to service etc.
3. Digitally signed so it cannot be modified or 
4. compact - smaller and sent as header
5. self contained - jwt token itself contain user details so no need to query db multi times - get userid/passwd once and generate token.
6. parts of jwt -  header, payload, signature.

header - {alg: HS256, type:JWT}
payload - {sub: 123, name: xyz, admin:true}
signature - HMACSHA256(base64Urlencoded(header)+"."+base64Urlencoded(payload) + secret)


We used JWT for Authentication used with Spring Security with DB 


sample code : https://www.javainuse.com/spring/boot-jwt

Jwts.builder().setClaims(claims).setSubject(subject).setIssuedAt(new Date(System.currentTimeMillis()))
				.setExpiration(new Date(System.currentTimeMillis() + JWT_TOKEN_VALIDITY * 1000))
				.signWith(SignatureAlgorithm.HS512, secret).compact();
	}
