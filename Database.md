## Handy views for cohort analysis

```
CREATE VIEW monthly_new_users AS
SELECT count(*) AS count,
  c.name AS community,
  date_trunc('month'::text, u.created_at)::date AS month
FROM users u,
  users_community uc,
  community c
WHERE u.id = uc.user_id AND uc.community_id = c.id
GROUP BY c.name, date_trunc('month'::text, u.created_at)::date
ORDER BY date_trunc('month'::text, u.created_at)::date DESC, count(*) DESC;
```

```
CREATE VIEW weekly_new_users AS
SELECT count(*) AS count,
  c.name AS community,
  date_trunc('week'::text, u.created_at)::date AS week
FROM users u,
  users_community uc,
  community c
WHERE u.id = uc.user_id AND uc.community_id = c.id
GROUP BY c.name, date_trunc('week'::text, u.created_at)::date
ORDER BY date_trunc('week'::text, u.created_at)::date DESC, count(*) DESC;
```

## View for post analysis

```
create view post_analysis as select u.name as person, 
  p.id as post_id,
  p.created_at, 
  t.name as tag, 
  p.type,
  c.name as community, 
  p.name as title, 
  substr(p.description, 0, 140) as description, 
  (select count(*) from comment where post_id = p.id) as num_comments,
  (select count(*) from vote where post_id = p.id) as num_likes
from 
  post p
    left join posts_tags pt on pt.post_id = p.id and pt.selected = true
    left join tags t on pt.tag_id = t.id
    join post_community pc on p.id = pc.post_id
    join community c on pc.community_id = c.id
    join users u on p.user_id = u.id
where u.id != 13986 -- axolotl
group by 1, 2, 3, 4, 5, 6, 7
order by p.created_at desc;
```