웹툰의 리스트를 조회하는 쿼리를 최적화하는 과정에서 JOIN 대신 STRAIGHT_JOIN을 사용했었다. 하지만 QueryDsl에서는 STRAIGHT_JOIN을 제공하고 있지 않기 때문에 raw query로 해당 쿼리를 작성했었다.

## Raw Query

해당 쿼리를 raw query로 작성했을 때 다음과 같다.

```java
        StringBuilder rawQuery = new StringBuilder();

        rawQuery
            .append("SELECT DISTINCT")
            .append(
                " w.id, w.name, w.description, w.thumbnail, p.name as platform_name, w.views, w.updated_at, "
                    + "(SELECT count(*) FROM webtoon_recommend as wr WHERE wr.webtoon_id = w.id) as recommend_count, "
                    + "(SELECT 1 FROM webtoon_recommend as wr2 INNER JOIN user as u ON u.username = \""
                    + username
                    + "\" and wr2.user_id = u.id and wr2.webtoon_id = w.id) as is_recommended, "
                    + "(SELECT 1 FROM bookmark as b INNER JOIN user as u on u.username = \""
                    + username
                    + "\" and b.user_id = u.id and b.webtoon_id = w.id) as is_bookmarked")
            .append(" FROM webtoon as w")
            .append(" STRAIGHT_JOIN platform as p")
            .append(" ON w.platform_id = p.id");

        if (platforms != null) {
            rawQuery.append(" and p.name in (" + listToString(platforms) + ")");
        }

        if (genres != null) {
            rawQuery.append(" STRAIGHT_JOIN webtoon_genre as wg"
                + " ON wg.webtoon_id = w.id"
                + " STRAIGHT_JOIN genre as g"
                + " ON wg.genre_id = g.id and g.name in (" + listToString(genres) + ")");
        }

        if (daysOfWeek != null) {
            rawQuery.append(" STRAIGHT_JOIN webtoon_day_of_week as wdow"
                + " ON wdow.webtoon_id = w.id "
                + " STRAIGHT_JOIN day_of_week as dow"
                + " ON wdow.day_of_week_id = dow.id and dow.day_of_week in (" + listToString(
                daysOfWeek) + ")");
        }

        if (name != null) {
            rawQuery.append(" WHERE w.name LIKE \'%" + name + "%\'");
        }

        rawQuery
            .append(" ORDER BY " + sortToString(pageable.getSort()))
            .append(
                " limit " + pageable.getOffset() + "," + (Integer.valueOf(pageable.getPageSize())
                    + 1))
            .append(";");

        List<WebtoonInfo> webtoonInfoList = jdbcTemplate.query(rawQuery.toString(),
            (rs, rowNum) -> new WebtoonInfo(
                rs.getLong("id"),
                rs.getString("name"),
                rs.getString("description"),
                rs.getString("platform_name"),
                rs.getString("thumbnail"),
                rs.getInt("views"),
                rs.getInt("recommend_count"),
                rs.getInt("is_recommended"),
                rs.getInt("is_bookmarked")
            )
        );
```

위와 같은 형태이다. 쿼리가 길기 때문에 상당히 지저분하다. 해당 쿼리가 어디에서 잘못됐는지 찾는 것도 힘들다. 이런 부분이 마음에 너무 안들었다. 그래서 QueryDsl로 STRAIGHT_JOIN을 사용할 방법이 없을까 생각했다.

그래서 찾은 것이 StatementInspector이다.

## StatementInspector

StatementInspector란 하이버네이트에서 제공하는 기능이다. 생성된 SQL문을 후에 수정할 수 있다. StatementInspector interface를 구현 후 hibernate config에 추가해주면 된다.

```java
        jpaQueryFactory.selectFrom(webtoon)
            .setHint(QueryHints.COMMENT, "straight_join")
            .join(platform)
            .on(webtoon.platform.eq(platform))
            .fetch();
```

```
Hibernate: 
    /* straight_join */ select
        w1_0.id,
        w1_0.created_at,
        w1_0.description,
        w1_0.name,
        w1_0.platform_id,
        w1_0.status,
        w1_0.thumbnail,
        w1_0.updated_at,
        w1_0.views 
    from
        webtoon w1_0 
    join
        platform p1_0 
            on w1_0.platform_id=p1_0.id
```

위 처럼 setHint에 QueryHints.COMMENT와 문자를 넣어주면 넣어준 문자의 이름으로 query가 생성된다. 이를 이용해서 StatementInspector를 구현해보자.

```java
public class QueryInspector implements StatementInspector {

    private final static String STRAIGHT_JOIN = "straight_join";

    @Override
    public String inspect(String sql) {
        if (sql.contains(STRAIGHT_JOIN)) {
            sql = sql.replace("join", "straight_join");
        }

        return sql;
    }
}
```

간단하게 위와 같이 구현했다. sql에 straight_join이 있을 경우 join을 straight_join으로 변경한다.

```java
@Configuration
public class HibernateConfig {

    @Bean
    public HibernatePropertiesCustomizer hibernatePropertiesCustomizer() {
        return (hibernateProperties) -> {
            hibernateProperties.put(AvailableSettings.STATEMENT_INSPECTOR, new QueryInspector());
        };
    }
}
```

구현한 StatementInspector를 Hibernate에서 실행할 수 있도록 위와 같이 등록해주어야 한다. 그리고 위에 쿼리를 다시 실행해보면

```
Hibernate: 
    /* straight_straight_join */ select
        w1_0.id,
        w1_0.created_at,
        w1_0.description,
        w1_0.name,
        w1_0.platform_id,
        w1_0.status,
        w1_0.thumbnail,
        w1_0.updated_at,
        w1_0.views 
    from
        webtoon w1_0 straight_join platform p1_0 
            on w1_0.platform_id=p1_0.id
```

join이 straight_join으로 변했다. 하지만 문제는 모든 join이 변한다는 것과 left join일 때도 변하여 SQL 예외가 발생한다는 것이다. 

