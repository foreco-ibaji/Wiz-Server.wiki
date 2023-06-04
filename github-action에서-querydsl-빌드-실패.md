## 🚨 상황 및 에러 로그
엔티티를 생성해서 develop 브랜치에 push하는데, 환경 설정할 때까지만 해도 잘 동작하던 github action에서 에러가 발생했습니다.
```
Attempt to recreate a file for type com.sesacthon.foreco.region.entity.QRegion
Attempt to recreate a file for type com.sesacthon.foreco.disposal.entity.QDisposal
Attempt to recreate a file for type com.sesacthon.foreco.trash.entity.QTrash
Attempt to recreate a file for type com.sesacthon.foreco.category.entity.QCategory
error: Attempt to recreate a file for type com.sesacthon.foreco.region.entity.QRegion
error: Attempt to recreate a file for type com.sesacthon.foreco.disposal.entity.QDisposal
error: Attempt to recreate a file for type com.sesacthon.foreco.trash.entity.QTrash
error: Attempt to recreate a file for type com.sesacthon.foreco.category.entity.QCategory
```

```
Annotation processor '' not found
```

## 👀 실패 원인
CI 과정에서 엔티티의 Q클래스가 이미 생성된 부분에 대한 에러였습니다.
build.gradle 파일에서 querydsl 관련 설정에 문제가 있다는 걸 파악했습니다.


## 🌈 해결 방안
`querydsl 기존 설정`
```java
configurations {
    querydsl.extendsFrom compileClasspath
}
``` 
`변경된 querydsl 설정`
```java
configurations {
	compileOnly {
		extendsFrom annotationProcessor
	}
	querydsl.extendsFrom compileClasspath
}
``` 

