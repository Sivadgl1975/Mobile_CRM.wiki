# Complete Enhanced Data Model with ER Flows for All Use Cases
## 🗄️ Core Entity Definitions & Relationships
### Entity Definitions

#### System Users: ** Anyone with login credentials (admins, managers, agents)**

#### Agents: **Subset of users who handle customer interactions**

#### Leads: **Potential customers/contacts**

#### Opportunities: **Qualified leads with deal potential**

#### Customers: **Converted leads with ongoing relationships**



<img width="1275" height="928" alt="image" src="https://github.com/user-attachments/assets/ed7d4786-eb9b-4db0-9ce8-2ff0166ab522" />
<img width="1263" height="933" alt="image" src="https://github.com/user-attachments/assets/88b1e4e0-0faa-4376-8910-856d4c840e42" />


# Complete Physical Data Model

## 1. Core System Tables

`-- SYSTEM USERS (All users with login access)`
`CREATE TABLE system_users (`
    `user_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),`
    `username VARCHAR(100) UNIQUE NOT NULL,`
    `email VARCHAR(255) UNIQUE NOT NULL,`
    `password_hash VARCHAR(255) NOT NULL,`
    `first_name VARCHAR(100) NOT NULL,`
    `last_name VARCHAR(100) NOT NULL,`
    `phone_number VARCHAR(50),`
    `user_type VARCHAR(50) DEFAULT 'agent' `
        `CHECK (user_type IN ('super_admin', 'tenant_admin', 'manager', 'agent', 'viewer')),`
    `is_active BOOLEAN DEFAULT true,`
    `last_login_at TIMESTAMPTZ,`
    `login_count INTEGER DEFAULT 0,`
    `timezone VARCHAR(50) DEFAULT 'UTC',`
    `language VARCHAR(10) DEFAULT 'en',`
    `created_at TIMESTAMPTZ DEFAULT NOW(),`
    `updated_at TIMESTAMPTZ DEFAULT NOW()`
`);`

`-- AGENTS (Subset of system_users with call handling capabilities)`
`CREATE TABLE agents (`
    `agent_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),`
    `user_id UUID REFERENCES system_users(user_id) ON DELETE CASCADE,`
    `agent_code VARCHAR(50) UNIQUE NOT NULL,`
    `agent_type VARCHAR(50) DEFAULT 'sales_agent' `
        `CHECK (agent_type IN ('sales_agent', 'support_agent', 'technical_agent', 'hybrid_agent')),`
    `skills JSONB, -- {"languages": ["en", "hi"], "products": ["milk", "cheese"], "expertise": ["billing"]}`
    `max_concurrent_calls INTEGER DEFAULT 3,`
    `availability_status VARCHAR(20) DEFAULT 'offline' `
        `CHECK (availability_status IN ('online', 'busy', 'break', 'offline', 'training')),`
    `current_calls_count INTEGER DEFAULT 0,`
    `performance_rating DECIMAL(3,2) DEFAULT 0.00,`
    `is_accepting_calls BOOLEAN DEFAULT true,`
    `created_at TIMESTAMPTZ DEFAULT NOW(),`
    `updated_at TIMESTAMPTZ DEFAULT NOW(),`
    
    `UNIQUE(user_id)`
`);`

`-- TENANTS (Multi-tenant isolation)`
`CREATE TABLE tenants (`
    `tenant_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),`
    `company_name VARCHAR(255) NOT NULL,`
    `subdomain VARCHAR(100) UNIQUE NOT NULL,`
    `custom_domain VARCHAR(255) UNIQUE,`
    `industry VARCHAR(100),`
    `company_size VARCHAR(50),`
    `status VARCHAR(20) DEFAULT 'active',`
    `created_at TIMESTAMPTZ DEFAULT NOW(),`
    `updated_at TIMESTAMPTZ DEFAULT NOW()`
`);`

`-- TENANT USERS (Link users to tenants with roles)`
`CREATE TABLE tenant_users (`
    `tenant_user_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),`
    `tenant_id UUID REFERENCES tenants(tenant_id) ON DELETE CASCADE,`
    `user_id UUID REFERENCES system_users(user_id) ON DELETE CASCADE,`
    `role_in_tenant VARCHAR(50) DEFAULT 'agent' `
        `CHECK (role_in_tenant IN ('admin', 'manager', 'agent', 'viewer')),`
    `is_active BOOLEAN DEFAULT true,`
    `assigned_date TIMESTAMPTZ DEFAULT NOW(),`
    `removed_date TIMESTAMPTZ,`
    
    `UNIQUE(tenant_id, user_id)`
`);`

`# 2. Lead & Customer Management`
`-- LEADS (Potential customers)`
`CREATE TABLE leads (`
    `lead_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),`
    `tenant_id UUID REFERENCES tenants(tenant_id) ON DELETE CASCADE,`
    `company_name VARCHAR(255),`
    `contact_first_name VARCHAR(100) NOT NULL,`
    `contact_last_name VARCHAR(100),`
    `contact_email VARCHAR(255),`
    `contact_phone VARCHAR(50) NOT NULL,`
    `company_industry VARCHAR(100),`
    `company_size VARCHAR(50),`
    `address JSONB, -- {street, city, state, zip, country, coordinates}`
    `lead_source VARCHAR(100) DEFAULT 'inbound_call',`
    `lead_status VARCHAR(50) DEFAULT 'new',`
    `lead_score INTEGER DEFAULT 0,`
    `priority VARCHAR(20) DEFAULT 'medium',`
    `estimated_value DECIMAL(15,2),`
    `assigned_agent_id UUID REFERENCES agents(agent_id),`
    `created_by UUID REFERENCES system_users(user_id),`
    `created_at TIMESTAMPTZ DEFAULT NOW(),`
    `updated_at TIMESTAMPTZ DEFAULT NOW(),`
    `next_follow_up TIMESTAMPTZ,`
    
    `INDEX idx_leads_tenant_status (tenant_id, lead_status),`
    `INDEX idx_leads_phone (contact_phone),`
    `INDEX idx_leads_assigned (assigned_agent_id)`
`);`

`-- CUSTOMERS (Converted leads)`
`CREATE TABLE customers (`
    `customer_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),`
    `tenant_id UUID REFERENCES tenants(tenant_id) ON DELETE CASCADE,`
    `lead_id UUID REFERENCES leads(lead_id),`
    `company_name VARCHAR(255) NOT NULL,`
    `customer_type VARCHAR(50) DEFAULT 'business' `
        `CHECK (customer_type IN ('individual', 'business', 'enterprise')),`
    `industry VARCHAR(100),`
    `size VARCHAR(50),`
    `billing_address JSONB,`
    `shipping_address JSONB,`
    `account_manager_id UUID REFERENCES agents(agent_id),`
    `customer_since TIMESTAMPTZ DEFAULT NOW(),`
    `status VARCHAR(20) DEFAULT 'active',`
    `credit_limit DECIMAL(15,2),`
    `payment_terms VARCHAR(100),`
    `created_at TIMESTAMPTZ DEFAULT NOW(),`
    `updated_at TIMESTAMPTZ DEFAULT NOW(),`
    
    `UNIQUE(tenant_id, lead_id)`
`);`

`-- CONTACT PERSONS (Multiple contacts per customer)`
`CREATE TABLE contact_persons (`
    `contact_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),`
    `customer_id UUID REFERENCES customers(customer_id) ON DELETE CASCADE,`
    `first_name VARCHAR(100) NOT NULL,`
    `last_name VARCHAR(100),`
    `email VARCHAR(255),`
    `phone VARCHAR(50),`
    `position VARCHAR(100),`
    `is_primary BOOLEAN DEFAULT false,`
    `department VARCHAR(100),`
    `notes TEXT,`
    `created_at TIMESTAMPTZ DEFAULT NOW(),`
    `updated_at TIMESTAMPTZ DEFAULT NOW(),`
    
    `INDEX idx_contact_customer (customer_id)`
`);`


`# 3. Comprehensive Call Management`

`-- CALL LOGS (Core call tracking)`
`CREATE TABLE call_logs (`
    `call_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),`
    `tenant_id UUID REFERENCES tenants(tenant_id) ON DELETE CASCADE,`
    `call_sid VARCHAR(255) UNIQUE, -- Telephony provider ID`
    `direction VARCHAR(10) NOT NULL CHECK (direction IN ('inbound', 'outbound')),`
    `from_number VARCHAR(50) NOT NULL,`
    `to_number VARCHAR(50) NOT NULL,`
    `caller_name VARCHAR(255),`
    `call_status VARCHAR(20) DEFAULT 'completed',`
    `duration_seconds INTEGER DEFAULT 0,`
    `recording_url TEXT,`
    `recording_duration INTEGER,`
    `call_start_time TIMESTAMPTZ,`
    `call_end_time TIMESTAMPTZ,`
    `queue_time INTEGER,`
    `wait_time INTEGER,`
    `created_at TIMESTAMPTZ DEFAULT NOW(),`
    
    `INDEX idx_calls_tenant_time (tenant_id, call_start_time),`
    `INDEX idx_calls_from_number (from_number)`
`) PARTITION BY RANGE (call_start_time);`

`-- CALL PARTICIPANTS (Who was involved in calls)`
`CREATE TABLE call_participants (`
    `participant_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),`
    `call_id UUID REFERENCES call_logs(call_id) ON DELETE CASCADE,`
    `agent_id UUID REFERENCES agents(agent_id) ON DELETE SET NULL,`
    `participant_number VARCHAR(50) NOT NULL,`
    `participant_type VARCHAR(20) NOT NULL,`
    `participant_name VARCHAR(255),`
    `join_time TIMESTAMPTZ,`
    `leave_time TIMESTAMPTZ,`
    `duration_seconds INTEGER DEFAULT 0,`
    `role VARCHAR(50),`
    
    `INDEX idx_participants_call (call_id),`
    `INDEX idx_participants_agent (agent_id)`
`);`

`-- CALL ACTIVITIES (Detailed call actions)`
`CREATE TABLE call_activities (`
    `activity_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),`
    `call_id UUID REFERENCES call_logs(call_id) ON DELETE CASCADE,`
    `agent_id UUID REFERENCES agents(agent_id),`
    `activity_type VARCHAR(50) NOT NULL `
        `CHECK (activity_type IN ('call_received', 'call_answered', 'call_hold', 'call_resume', `
                               `'call_transfer', 'call_conference', 'call_mute', 'call_unmute',`
                               `'call_disconnected', 'voicemail_left')),`
    `activity_timestamp TIMESTAMPTZ NOT NULL,`
    `duration_seconds INTEGER,`
    `metadata JSONB, -- {hold_reason: "checking information", transfer_to: "agent_123"}`
    `created_at TIMESTAMPTZ DEFAULT NOW(),`
    
    `INDEX idx_call_activities_call (call_id),`
    `INDEX idx_call_activities_agent (agent_id)`
`);`

`-- INTERNAL TRANSFERS (Call transfer tracking)`
`CREATE TABLE internal_transfers (`
    `transfer_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),`
    `call_id UUID REFERENCES call_logs(call_id) ON DELETE CASCADE,`
    `from_agent_id UUID REFERENCES agents(agent_id),`
    `to_agent_id UUID REFERENCES agents(agent_id),`
    `transfer_reason VARCHAR(255),`
    `transfer_timestamp TIMESTAMPTZ,`
    `transfer_type VARCHAR(50) DEFAULT 'warm' `
        `CHECK (transfer_type IN ('warm', 'cold', 'conference')),`
    `accepted BOOLEAN DEFAULT false,`
    `accepted_timestamp TIMESTAMPTZ,`
    `created_at TIMESTAMPTZ DEFAULT NOW(),`
    
    `INDEX idx_transfers_call (call_id),`
    `INDEX idx_transfers_from_agent (from_agent_id),`
    `INDEX idx_transfers_to_agent (to_agent_id)`
`);`

`-- CALL REMARKS (Agent notes per call)`
`CREATE TABLE call_remarks (`
    `remark_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),`
    `call_id UUID REFERENCES call_logs(call_id) ON DELETE CASCADE,`
    `agent_id UUID REFERENCES agents(agent_id),`
    `remark_type VARCHAR(50) DEFAULT 'general' `
        `CHECK (remark_type IN ('general', 'follow_up', 'issue', 'resolution', 'complaint', 'praise')),`
    `remark_text TEXT NOT NULL,`
    `is_private BOOLEAN DEFAULT false,`
    `follow_up_required BOOLEAN DEFAULT false,`
    `follow_up_date TIMESTAMPTZ,`
    `priority VARCHAR(20) DEFAULT 'medium',`
    `created_at TIMESTAMPTZ DEFAULT NOW(),`
    `updated_at TIMESTAMPTZ DEFAULT NOW(),`
    
    `INDEX idx_remarks_call (call_id),`
    `INDEX idx_remarks_agent (agent_id)`
`);`


`# 4. Activity Timeline & Follow-ups`

`-- ACTIVITY TIMELINE (Unified activity tracking)`
`CREATE TABLE activity_timeline (`
    `activity_timeline_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),`
    `tenant_id UUID REFERENCES tenants(tenant_id) ON DELETE CASCADE,`
    `lead_id UUID REFERENCES leads(lead_id) ON DELETE CASCADE,`
    `customer_id UUID REFERENCES customers(customer_id) ON DELETE CASCADE,`
    `activity_type VARCHAR(50) NOT NULL `
        `CHECK (activity_type IN ('call', 'email', 'meeting', 'note', 'task', 'file_upload', `
                               `'status_change', 'assignment', 'creation', 'conversion')),`
    `activity_title VARCHAR(255) NOT NULL,`
    `activity_description TEXT,`
    `activity_data JSONB, -- Flexible data storage for different activity types`
    `performed_by UUID REFERENCES system_users(user_id),`
    `performed_at TIMESTAMPTZ DEFAULT NOW(),`
    `related_call_id UUID REFERENCES call_logs(call_id),`
    `related_appointment_id UUID, -- References appointments table`
    `created_at TIMESTAMPTZ DEFAULT NOW(),`
    
    `INDEX idx_timeline_lead (lead_id),`
    `INDEX idx_timeline_customer (customer_id),`
    `INDEX idx_timeline_date (performed_at),`
    `INDEX idx_timeline_type (activity_type)`
`);`

`-- FOLLOW-UPS (Task management)`
`CREATE TABLE follow_ups (`
    `follow_up_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),`
    `tenant_id UUID REFERENCES tenants(tenant_id) ON DELETE CASCADE,`
    `lead_id UUID REFERENCES leads(lead_id) ON DELETE CASCADE,`
    `customer_id UUID REFERENCES customers(customer_id) ON DELETE CASCADE,`
    `assigned_agent_id UUID REFERENCES agents(agent_id),`
    `follow_up_type VARCHAR(50) NOT NULL,`
    `title VARCHAR(255) NOT NULL,`
    `description TEXT,`
    `due_date TIMESTAMPTZ NOT NULL,`
    `status VARCHAR(50) DEFAULT 'pending',`
    `priority VARCHAR(20) DEFAULT 'medium',`
    `completed_at TIMESTAMPTZ,`
    `completion_notes TEXT,`
    `related_call_id UUID REFERENCES call_logs(call_id),`
    `created_by UUID REFERENCES system_users(user_id),`
    `created_at TIMESTAMPTZ DEFAULT NOW(),`
    `updated_at TIMESTAMPTZ DEFAULT NOW(),`
    
    `INDEX idx_follow_ups_lead (lead_id),`
    `INDEX idx_follow_ups_agent (assigned_agent_id),`
    `INDEX idx_follow_ups_due_date (due_date)`
`);`


<img width="1275" height="928" alt="image" src="https://github.com/user-attachments/assets/ed7d4786-eb9b-4db0-9ce8-2ff0166ab522" />


<img width="1263" height="933" alt="image" src="https://github.com/user-attachments/assets/88b1e4e0-0faa-4376-8910-856d4c840e42" />

