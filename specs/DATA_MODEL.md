# DATA_MODEL.md

users(id, email, role)
episodes(id, date, status, mode)
episode_assets(id, episode_id, lang, type, uri)
headlines(id, episode_id, title, url)
agent_configs(id, key, revision, config_json)
tool_configs(id, key, config_json)
memory_entries(id, namespace, embedding)
