
Table card_tasks {
  id integer [primary key]
  description string 
  completed boolean
  card_id integer
  created_at date
  updated_at date
}