# Spring

## Package

- common
- security
- error
- domain (domain name)
  - dto
  - service
  - domain(entity)
  - controller
  - repository

## Controller

> 컨트롤러 클래스 내의 메서드 명 : `도메인+접미사`

- postList() : **목록 조회** 유형의 controller 메서드
- postDetails() : **단 건 상세 조회** 유형
- postSave() : 등록/수정/삭제 가 **동시**에 일어나는 유형
- postAdd() : **등록만** 하는 유형
- postModify() : **수정만** 하는 유형
- postRemove() : **삭제만** 하는 유형

## Service

> 서비스 클래스 내의 메서드 명 : `접두사+도메인`

- getPost : 조회 유형의 service 메서드
- addPost : 등록 유형
- modifyPost : 변경 유형
- removePost : 삭제 유형
- savePost() : 등록/수정/삭제 가 동시에 일어나는 유형

## Entity

```java
@Entity
@Table(name = "member")
@Getter
@Builder
@AllArgsConstructor
@NoArgsConstructor(access = AccessLevel.PROTECTED)
public class Member extends BaseEntity {
	
	@Id
	@GeneratedValue
	@Column(name = "study_id")
	private Long id;

	@Column(name = "username", ...)
	private String username;

	private String name;
}
```

- @Setter, @ToString, @Data, @Value … 등 금지

### 참고

- [https://cheese10yun.github.io/jpa-preference/](https://cheese10yun.github.io/jpa-preference/)

## DTO

```java
@Data
public class MemberDto {
	
    private Long id;

    private String username;

    private String name;

    // 편의에 따라
    public static MemberDto of(Member member) {
    }
}
```

- DTO는 자유롭게...