
Basic Authentication Using Spring Security :
With two steps, you can enable the Basic Authentication in Spring Security Configuration.
1. Configure httpBasic : Configures HTTP Basic authentication.
2. Configure authentication entry point with BasicAuthenticationEntryPoint

**
 For any sort of Security implementation, ranging from Basic authentication to a full fledged OAuth2 implementation, HTTPS is a must have. Without HTTPS, no matter what your implementation is, security is vulnerable to be compromised.


http://websystique.com/spring-security/secure-spring-rest-api-using-basic-authentication/

Explained in Simple Words : 
https://www.quora.com/How-can-I-implement-Spring-Security-in-simple-words
https://www.quora.com/How-do-I-secure-the-REST-API-in-Spring-Boot

https://www.youtube.com/watch?v=hF-iMHpl970&list=PLVApX3evDwJ1d0lKKHssPQvzv2Ao3e__Q&index=11

Header - Authentication - Basic encoded
username:password encoded


Basic Authentication 

@EnableWebSecurity
@Configuration
class WebConfig extends WebSecurityConfigurationAdapter

@override
void configure(AuthenticationManagerBuilder auth)


@Override
void configure(HttpSecurity http)
