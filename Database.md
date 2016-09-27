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