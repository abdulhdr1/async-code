# Supabase Setup Guide

This guide will help you set up Supabase for the async-code project.

## Quick Setup

1. **Create a Supabase Account**
   - Go to [https://supabase.com](https://supabase.com)
   - Sign up for a free account

2. **Create a New Project**
   - Click "New Project"
   - Enter project details:
     - Name: `async-code` (or your preferred name)
     - Database Password: Choose a strong password
     - Region: Select closest to you

3. **Get Your API Credentials**
   - Go to Settings → API
   - Copy these values:
     - **Project URL**: This is your `SUPABASE_URL`
     - **Service Role Key**: This is your `SUPABASE_SERVICE_ROLE_KEY` (under "Project API keys")

4. **Create Database Tables**

   Go to SQL Editor and run this script:

   ```sql
   -- Create projects table
   CREATE TABLE projects (
       id SERIAL PRIMARY KEY,
       user_id TEXT NOT NULL,
       name TEXT NOT NULL,
       description TEXT,
       repo_url TEXT NOT NULL,
       repo_name TEXT NOT NULL,
       repo_owner TEXT NOT NULL,
       settings JSONB DEFAULT '{}',
       is_active BOOLEAN DEFAULT true,
       created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
       updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
   );

   -- Create tasks table
   CREATE TABLE tasks (
       id SERIAL PRIMARY KEY,
       user_id TEXT NOT NULL,
       project_id INTEGER REFERENCES projects(id) ON DELETE CASCADE,
       repo_url TEXT,
       target_branch TEXT DEFAULT 'main',
       agent TEXT DEFAULT 'claude',
       status TEXT DEFAULT 'pending',
       container_id TEXT,
       commit_hash TEXT,
       git_diff TEXT,
       git_patch TEXT,
       changed_files JSONB DEFAULT '[]',
       error TEXT,
       chat_messages JSONB DEFAULT '[]',
       execution_metadata JSONB DEFAULT '{}',
       created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
       updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
       started_at TIMESTAMP WITH TIME ZONE,
       completed_at TIMESTAMP WITH TIME ZONE
   );

   -- Create indexes for better performance
   CREATE INDEX idx_projects_user_id ON projects(user_id);
   CREATE INDEX idx_tasks_user_id ON tasks(user_id);
   CREATE INDEX idx_tasks_project_id ON tasks(project_id);
   CREATE INDEX idx_tasks_status ON tasks(status);

   -- Create updated_at triggers
   CREATE OR REPLACE FUNCTION update_updated_at_column()
   RETURNS TRIGGER AS$
   BEGIN
       NEW.updated_at = NOW();
       RETURN NEW;
   END;
$ language 'plpgsql';

   CREATE TRIGGER update_projects_updated_at BEFORE UPDATE ON projects
       FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

   CREATE TRIGGER update_tasks_updated_at BEFORE UPDATE ON tasks
       FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();
   ```

5. **Update Your Environment Variables**

   Edit `server/.env` and add your credentials:
   ```
   SUPABASE_URL=https://your-project.supabase.co
   SUPABASE_SERVICE_ROLE_KEY=your-service-role-key-here
   ```

## Testing the Connection

After setting up, restart your Docker containers:

```bash
docker-compose down
docker-compose up --build
```

The backend should now connect to Supabase without warnings.

## Optional: Row Level Security (RLS)

For production use, you should enable RLS:

```sql
-- Enable RLS
ALTER TABLE projects ENABLE ROW LEVEL SECURITY;
ALTER TABLE tasks ENABLE ROW LEVEL SECURITY;

-- Create policies (adjust based on your auth strategy)
CREATE POLICY "Users can view their own projects" ON projects
    FOR SELECT USING (user_id = current_user_id());

CREATE POLICY "Users can insert their own projects" ON projects
    FOR INSERT WITH CHECK (user_id = current_user_id());

CREATE POLICY "Users can update their own projects" ON projects
    FOR UPDATE USING (user_id = current_user_id());

CREATE POLICY "Users can delete their own projects" ON projects
    FOR DELETE USING (user_id = current_user_id());

-- Similar policies for tasks table
CREATE POLICY "Users can view their own tasks" ON tasks
    FOR SELECT USING (user_id = current_user_id());

CREATE POLICY "Users can insert their own tasks" ON tasks
    FOR INSERT WITH CHECK (user_id = current_user_id());

CREATE POLICY "Users can update their own tasks" ON tasks
    FOR UPDATE USING (user_id = current_user_id());

CREATE POLICY "Users can delete their own tasks" ON tasks
    FOR DELETE USING (user_id = current_user_id());
```

Note: The `current_user_id()` function would need to be implemented based on your authentication method.