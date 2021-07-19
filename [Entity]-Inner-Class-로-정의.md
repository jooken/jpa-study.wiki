```java
public class Entity001 {
    @Getter
    @NoArgsConstructor(access = AccessLevel.PROTECTED)
    @Entity
    public static class MemberEnt {
        @Id
        private Long memberId;
        private String memberName;
        
        @Builder
        public MemberEnt(Long memberId, String memberName) {
            Assert.notNull(memberId, "The memberId CANNOT be null");
            Assert.hasText(memberName, "The memberName CANNOT be empty");
            
            this.memberId = memberId;
            this.memberName = memberName;
        }
    }
}
```

위와 같이 Inner Class 로 엔티티를 정의할 경우,

테이블은 아래와 같이 조회할 수 있습니다.
```sql
SELECT * FROM "ENTITY001$MEMBERENT"
```
