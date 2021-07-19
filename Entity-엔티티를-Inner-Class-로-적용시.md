```java
    @Getter
    @NoArgsConstructor(access = AccessLevel.PROTECTED)
    @Entity
    static class MemberEnt {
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
```

[참고] inner class 를 static 으로 지정하지 않을 경우 @Builder 를 지정할 수 없었음

inner class 가 문제라면 다른 모듈의 아래에 추가로 디폴트 수준으로 클래스를 정의 해도 역시 엔티티를 불러오지 못합니다.
즉, 독립된 엔티티로 정의해야만 가능하다는 것이쥬

