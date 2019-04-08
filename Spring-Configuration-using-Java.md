## Three ways of Configuration Spring Container

* Full XML Config
* XML Component Scan
* Java configuration Class (No XML)

## Development process

**Create a java class and annotate as @Configuration**

`@Configuration`
`public class SportConfig {`
	
`}`

**Add Component scanning support @ComponentScan (Optional)**

`@Configuration`
`@ComponentScan("com.luv2code.springdemo")`
`public class SportConfig {`
	
`}`

**Read Spring Java Configuration class**

`AnnotationConfigApplicationContext context = new AnnotationConfigApplicationContext(SportConfig.class);`

**Retrieve Bean from Spring Container**

`Coach theCoach = context.getBean("tennisCoach", Coach.class);`
		
		
