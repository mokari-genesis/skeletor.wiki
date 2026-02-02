`-- =========================================================`
`-- nilo v1 - Postgres DDL (full version)`
`-- =========================================================`

`-- 1) Extensions`
`CREATE EXTENSION IF NOT EXISTS pgcrypto; -- gen_random_uuid()`

`-- 2) Optional schema namespace`
`-- If you don't want a separate schema, remove this and the "nilo." prefixes.`
`CREATE SCHEMA IF NOT EXISTS nilo;`

`-- =========================================================`
`-- 3) Enums`
`-- =========================================================`

`DO $$ BEGIN`
  `CREATE TYPE nilo.appointment_status AS ENUM (`
    `'pending',`
    `'confirmed',`
    `'in_progress',`
    `'completed',`
    `'canceled'`
  `);`
`EXCEPTION`
  `WHEN duplicate_object THEN NULL;`
`END $$;`

`DO $$ BEGIN`
  `CREATE TYPE nilo.patient_sex AS ENUM ('male', 'female', 'other', 'unknown');`
`EXCEPTION`
  `WHEN duplicate_object THEN NULL;`
`END $$;`

`DO $$ BEGIN`
  `CREATE TYPE nilo.contact_type AS ENUM ('mobile_phone', 'home_phone', 'work_phone', 'email', 'address', 'workplace');`
`EXCEPTION`
  `WHEN duplicate_object THEN NULL;`
`END $$;`

`DO $$ BEGIN`
  `CREATE TYPE nilo.igss_type AS ENUM ('titular', 'beneficiario', 'dependiente');`
`EXCEPTION`
  `WHEN duplicate_object THEN NULL;`
`END $$;`

`DO $$ BEGIN`
  `CREATE TYPE nilo.habit_type AS ENUM ('smoking', 'alcohol', 'drugs', 'exercise', 'diet', 'other');`
`EXCEPTION`
  `WHEN duplicate_object THEN NULL;`
`END $$;`

`-- =========================================================`
`-- 4) Tenant / Users / Roles / Permissions`
`-- =========================================================`

`CREATE TABLE IF NOT EXISTS nilo.companies (`
  `id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),`
  `name            text NOT NULL,`
  `contact_email   text,`
  `contact_phone   text,`
  `address_text    text,`
  `is_active       boolean NOT NULL DEFAULT true,`
  `created_at      timestamptz NOT NULL DEFAULT now(),`
  `updated_at      timestamptz NOT NULL DEFAULT now()`
`);`

`CREATE TABLE IF NOT EXISTS nilo.users (`
  `id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),`
  `company_id      uuid NOT NULL REFERENCES nilo.companies(id) ON DELETE CASCADE,`
  `email           text NOT NULL,`
  `password_hash   text, -- if using internal auth; otherwise store external auth subject`
  `first_name      text,`
  `last_name       text,`
  `is_active       boolean NOT NULL DEFAULT true,`
  `created_at      timestamptz NOT NULL DEFAULT now(),`
  `updated_at      timestamptz NOT NULL DEFAULT now(),`
  `UNIQUE (company_id, email)`
`);`

`CREATE TABLE IF NOT EXISTS nilo.roles (`
  `id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),`
  `company_id      uuid NOT NULL REFERENCES nilo.companies(id) ON DELETE CASCADE,`
  `name            text NOT NULL,`
  `description     text,`
  `is_active       boolean NOT NULL DEFAULT true,`
  `created_at      timestamptz NOT NULL DEFAULT now(),`
  `updated_at      timestamptz NOT NULL DEFAULT now(),`
  `UNIQUE (company_id, name)`
`);`

`CREATE TABLE IF NOT EXISTS nilo.permissions (`
  `id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),`
  `code            text NOT NULL UNIQUE, -- e.g. patients.read`
  `description     text`
`);`

`CREATE TABLE IF NOT EXISTS nilo.role_permissions (`
  `role_id         uuid NOT NULL REFERENCES nilo.roles(id) ON DELETE CASCADE,`
  `permission_id   uuid NOT NULL REFERENCES nilo.permissions(id) ON DELETE CASCADE,`
  `created_at      timestamptz NOT NULL DEFAULT now(),`
  `PRIMARY KEY (role_id, permission_id)`
`);`

`CREATE TABLE IF NOT EXISTS nilo.user_roles (`
  `user_id         uuid NOT NULL REFERENCES nilo.users(id) ON DELETE CASCADE,`
  `role_id         uuid NOT NULL REFERENCES nilo.roles(id) ON DELETE CASCADE,`
  `created_at      timestamptz NOT NULL DEFAULT now(),`
  `PRIMARY KEY (user_id, role_id)`
`);`

`CREATE TABLE IF NOT EXISTS nilo.company_preferences (`
  `company_id          uuid PRIMARY KEY REFERENCES nilo.companies(id) ON DELETE CASCADE,`
  `default_currency    text,`
  `default_timezone    text,`
  `default_location    text,`
  `created_at          timestamptz NOT NULL DEFAULT now(),`
  `updated_at          timestamptz NOT NULL DEFAULT now()`
`);`

`-- Optional: doctor-specific profile (if you need licensing/specialty later)`
`CREATE TABLE IF NOT EXISTS nilo.doctor_profiles (`
  `user_id         uuid PRIMARY KEY REFERENCES nilo.users(id) ON DELETE CASCADE,`
  `license_number  text,`
  `specialty       text,`
  `created_at      timestamptz NOT NULL DEFAULT now(),`
  `updated_at      timestamptz NOT NULL DEFAULT now()`
`);`

`-- =========================================================`
`-- 5) Patients (core + contacts + insurance + flexible fields)`
`-- =========================================================`

`CREATE TABLE IF NOT EXISTS nilo.patients (`
  `id                uuid PRIMARY KEY DEFAULT gen_random_uuid(),`
  `company_id        uuid NOT NULL REFERENCES nilo.companies(id) ON DELETE CASCADE,`

  `-- Doc mentions "UUID" as an identification number; keep a dedicated field`
  `identification_uuid uuid,`

  `first_name        text NOT NULL,`
  `last_name         text NOT NULL,`
  `dob               date,`
  `sex               nilo.patient_sex NOT NULL DEFAULT 'unknown',`
  `marital_status    text,`
  `profession        text,`
  `photo_url         text,`

  `created_at        timestamptz NOT NULL DEFAULT now(),`
  `updated_at        timestamptz NOT NULL DEFAULT now(),`

  `UNIQUE (company_id, identification_uuid)`
`);`

`CREATE TABLE IF NOT EXISTS nilo.patient_contacts (`
  `id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),`
  `patient_id      uuid NOT NULL REFERENCES nilo.patients(id) ON DELETE CASCADE,`
  `type            nilo.contact_type NOT NULL,`
  `value           text NOT NULL,`
  `is_primary      boolean NOT NULL DEFAULT false,`
  `created_at      timestamptz NOT NULL DEFAULT now()`
`);`

`CREATE INDEX IF NOT EXISTS idx_patient_contacts_patient ON nilo.patient_contacts(patient_id);`

`CREATE TABLE IF NOT EXISTS nilo.patient_emergency_contacts (`
  `id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),`
  `patient_id      uuid NOT NULL REFERENCES nilo.patients(id) ON DELETE CASCADE,`
  `name            text NOT NULL,`
  `phone           text NOT NULL,`
  `relationship    text,`
  `created_at      timestamptz NOT NULL DEFAULT now()`
`);`

`CREATE INDEX IF NOT EXISTS idx_patient_emergency_patient ON nilo.patient_emergency_contacts(patient_id);`

`CREATE TABLE IF NOT EXISTS nilo.patient_insurance (`
  `id                uuid PRIMARY KEY DEFAULT gen_random_uuid(),`
  `patient_id        uuid NOT NULL REFERENCES nilo.patients(id) ON DELETE CASCADE,`
  `has_insurance     boolean NOT NULL DEFAULT false,`
  `provider_name     text,`
  `policy_number     text,`
  `certificate_number text,`
  `has_igss          boolean NOT NULL DEFAULT false,`
  `igss_type         nilo.igss_type,`
  `created_at        timestamptz NOT NULL DEFAULT now(),`
  `updated_at        timestamptz NOT NULL DEFAULT now()`
`);`

`CREATE UNIQUE INDEX IF NOT EXISTS uq_patient_insurance_patient ON nilo.patient_insurance(patient_id);`

`-- Flexible key/value attributes for “otros datos” + “campos configurables”`
`CREATE TABLE IF NOT EXISTS nilo.patient_attributes (`
  `id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),`
  `patient_id      uuid NOT NULL REFERENCES nilo.patients(id) ON DELETE CASCADE,`
  `key             text NOT NULL,`
  `value_text      text,`
  `value_jsonb     jsonb,`
  `created_at      timestamptz NOT NULL DEFAULT now(),`
  `UNIQUE (patient_id, key)`
`);`

`CREATE INDEX IF NOT EXISTS idx_patient_attrs_patient ON nilo.patient_attributes(patient_id);`
`CREATE INDEX IF NOT EXISTS idx_patient_attrs_key ON nilo.patient_attributes(key);`

`-- =========================================================`
`-- 6) Patient Medical History / Habits / Current Medications`
`-- =========================================================`

`CREATE TABLE IF NOT EXISTS nilo.patient_conditions (`
  `id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),`
  `patient_id      uuid NOT NULL REFERENCES nilo.patients(id) ON DELETE CASCADE,`
  `name            text NOT NULL,`
  `notes           text,`
  `is_active       boolean NOT NULL DEFAULT true,`
  `created_at      timestamptz NOT NULL DEFAULT now()`
`);`

`CREATE TABLE IF NOT EXISTS nilo.patient_allergies (`
  `id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),`
  `patient_id      uuid NOT NULL REFERENCES nilo.patients(id) ON DELETE CASCADE,`
  `substance       text NOT NULL,`
  `reaction        text,`
  `severity        text,`
  `notes           text,`
  `created_at      timestamptz NOT NULL DEFAULT now()`
`);`

`CREATE TABLE IF NOT EXISTS nilo.patient_surgeries (`
  `id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),`
  `patient_id      uuid NOT NULL REFERENCES nilo.patients(id) ON DELETE CASCADE,`
  `procedure_name  text NOT NULL,`
  `performed_at    date,`
  `notes           text,`
  `created_at      timestamptz NOT NULL DEFAULT now()`
`);`

`CREATE TABLE IF NOT EXISTS nilo.patient_traumas (`
  `id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),`
  `patient_id      uuid NOT NULL REFERENCES nilo.patients(id) ON DELETE CASCADE,`
  `description     text NOT NULL,`
  `occurred_at     date,`
  `notes           text,`
  `created_at      timestamptz NOT NULL DEFAULT now()`
`);`

`CREATE TABLE IF NOT EXISTS nilo.patient_family_history (`
  `id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),`
  `patient_id      uuid NOT NULL REFERENCES nilo.patients(id) ON DELETE CASCADE,`
  `condition       text NOT NULL,`
  `relative        text, -- mother/father/sibling/etc.`
  `notes           text,`
  `created_at      timestamptz NOT NULL DEFAULT now()`
`);`

`CREATE TABLE IF NOT EXISTS nilo.patient_habits (`
  `id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),`
  `patient_id      uuid NOT NULL REFERENCES nilo.patients(id) ON DELETE CASCADE,`
  `habit_type      nilo.habit_type NOT NULL,`
  `frequency       text,`
  `notes           text,`
  `created_at      timestamptz NOT NULL DEFAULT now()`
`);`

`-- =========================================================`
`-- 7) Medical Configuration Catalogs`
`-- (medications, diagnoses, frequencies, schedules, units, cancel reasons, adherence questions)`
`-- =========================================================`

`CREATE TABLE IF NOT EXISTS nilo.measurement_units (`
  `id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),`
  `company_id      uuid NOT NULL REFERENCES nilo.companies(id) ON DELETE CASCADE,`
  `name            text NOT NULL,   -- "Miligramos"`
  `abbr            text,            -- "mg"`
  `is_active       boolean NOT NULL DEFAULT true,`
  `created_at      timestamptz NOT NULL DEFAULT now(),`
  `UNIQUE (company_id, name)`
`);`

`CREATE TABLE IF NOT EXISTS nilo.medication_catalog (`
  `id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),`
  `company_id      uuid NOT NULL REFERENCES nilo.companies(id) ON DELETE CASCADE,`
  `brand_name      text,`
  `generic_name    text,`
  `lab_name        text,`
  `is_active       boolean NOT NULL DEFAULT true,`
  `created_at      timestamptz NOT NULL DEFAULT now(),`
  `updated_at      timestamptz NOT NULL DEFAULT now()`
`);`

`CREATE INDEX IF NOT EXISTS idx_med_catalog_company ON nilo.medication_catalog(company_id);`

`CREATE TABLE IF NOT EXISTS nilo.diagnosis_catalog (`
  `id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),`
  `company_id      uuid NOT NULL REFERENCES nilo.companies(id) ON DELETE CASCADE,`
  `code            text,`
  `name            text NOT NULL,`
  `category        text,`
  `description     text,`
  `is_active       boolean NOT NULL DEFAULT true,`
  `created_at      timestamptz NOT NULL DEFAULT now(),`
  `updated_at      timestamptz NOT NULL DEFAULT now()`
`);`

`CREATE INDEX IF NOT EXISTS idx_dx_catalog_company ON nilo.diagnosis_catalog(company_id);`
`CREATE UNIQUE INDEX IF NOT EXISTS uq_dx_catalog_code_company ON nilo.diagnosis_catalog(company_id, code);`

`CREATE TABLE IF NOT EXISTS nilo.medication_frequencies (`
  `id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),`
  `company_id      uuid NOT NULL REFERENCES nilo.companies(id) ON DELETE CASCADE,`
  `name            text NOT NULL, -- "Cada 8 horas"`
  `is_active       boolean NOT NULL DEFAULT true,`
  `created_at      timestamptz NOT NULL DEFAULT now(),`
  `UNIQUE (company_id, name)`
`);`

`CREATE TABLE IF NOT EXISTS nilo.medication_schedules (`
  `id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),`
  `company_id      uuid NOT NULL REFERENCES nilo.companies(id) ON DELETE CASCADE,`
  `name            text NOT NULL, -- "En ayunas"`
  `is_active       boolean NOT NULL DEFAULT true,`
  `created_at      timestamptz NOT NULL DEFAULT now(),`
  `UNIQUE (company_id, name)`
`);`

`CREATE TABLE IF NOT EXISTS nilo.cancellation_reasons (`
  `id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),`
  `company_id      uuid NOT NULL REFERENCES nilo.companies(id) ON DELETE CASCADE,`
  `name            text NOT NULL,`
  `is_active       boolean NOT NULL DEFAULT true,`
  `created_at      timestamptz NOT NULL DEFAULT now(),`
  `UNIQUE (company_id, name)`
`);`

`CREATE TABLE IF NOT EXISTS nilo.adherence_questions (`
  `id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),`
  `company_id      uuid NOT NULL REFERENCES nilo.companies(id) ON DELETE CASCADE,`
  `question_text   text NOT NULL,`
  `is_active       boolean NOT NULL DEFAULT true,`
  `display_order   int NOT NULL DEFAULT 0,`
  `created_at      timestamptz NOT NULL DEFAULT now()`
`);`

`-- Config: what extra patient data can be captured / toggles`
`CREATE TABLE IF NOT EXISTS nilo.company_patient_data_config (`
  `company_id      uuid PRIMARY KEY REFERENCES nilo.companies(id) ON DELETE CASCADE,`
  `config_jsonb    jsonb NOT NULL DEFAULT '{}'::jsonb,`
  `updated_at      timestamptz NOT NULL DEFAULT now()`
`);`

`-- =========================================================`
`-- 8) Resources / Types / Dependencies / Blockers`
`-- =========================================================`

`CREATE TABLE IF NOT EXISTS nilo.resource_types (`
  `id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),`
  `company_id      uuid NOT NULL REFERENCES nilo.companies(id) ON DELETE CASCADE,`
  `name            text NOT NULL,`
  `description     text,`
  `is_active       boolean NOT NULL DEFAULT true,`
  `created_at      timestamptz NOT NULL DEFAULT now(),`
  `updated_at      timestamptz NOT NULL DEFAULT now(),`
  `UNIQUE (company_id, name)`
`);`

`CREATE TABLE IF NOT EXISTS nilo.resources (`
  `id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),`
  `company_id      uuid NOT NULL REFERENCES nilo.companies(id) ON DELETE CASCADE,`
  `resource_type_id uuid NOT NULL REFERENCES nilo.resource_types(id),`
  `name            text NOT NULL,`
  `code            text,`
  `description     text,`

  `-- prep/usage/cleanup times mentioned in your requirements`
  `prep_minutes    int NOT NULL DEFAULT 0,`
  `usage_minutes   int NOT NULL DEFAULT 0,`
  `cleanup_minutes int NOT NULL DEFAULT 0,`

  `is_active       boolean NOT NULL DEFAULT true,`
  `created_at      timestamptz NOT NULL DEFAULT now(),`
  `updated_at      timestamptz NOT NULL DEFAULT now(),`

  `UNIQUE (company_id, name)`
`);`

`CREATE INDEX IF NOT EXISTS idx_resources_company ON nilo.resources(company_id);`
`CREATE INDEX IF NOT EXISTS idx_resources_type ON nilo.resources(resource_type_id);`

`CREATE TABLE IF NOT EXISTS nilo.resource_dependencies (`
  `resource_id             uuid NOT NULL REFERENCES nilo.resources(id) ON DELETE CASCADE,`
  `depends_on_resource_id  uuid NOT NULL REFERENCES nilo.resources(id) ON DELETE CASCADE,`
  `created_at              timestamptz NOT NULL DEFAULT now(),`
  `PRIMARY KEY (resource_id, depends_on_resource_id),`
  `CHECK (resource_id <> depends_on_resource_id)`
`);`

`CREATE TABLE IF NOT EXISTS nilo.appointment_blockers (`
  `id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),`
  `company_id      uuid NOT NULL REFERENCES nilo.companies(id) ON DELETE CASCADE,`
  `resource_id     uuid NOT NULL REFERENCES nilo.resources(id) ON DELETE CASCADE,`
  `start_at        timestamptz NOT NULL,`
  `end_at          timestamptz NOT NULL,`
  `reason          text,`
  `created_by_user_id uuid REFERENCES nilo.users(id),`
  `created_at      timestamptz NOT NULL DEFAULT now(),`
  `CHECK (end_at > start_at)`
`);`

`CREATE INDEX IF NOT EXISTS idx_blockers_resource_time ON nilo.appointment_blockers(resource_id, start_at, end_at);`

`-- =========================================================`
`-- 9) Appointment Books / Appointments / Appointment Resources`
`-- =========================================================`

`CREATE TABLE IF NOT EXISTS nilo.appointment_books (`
  `id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),`
  `company_id      uuid NOT NULL REFERENCES nilo.companies(id) ON DELETE CASCADE,`
  `name            text NOT NULL,`
  `start_date      date NOT NULL,`
  `end_date        date NOT NULL,`
  `description     text,`
  `is_active       boolean NOT NULL DEFAULT true,`
  `created_at      timestamptz NOT NULL DEFAULT now(),`
  `updated_at      timestamptz NOT NULL DEFAULT now(),`
  `CHECK (end_date >= start_date),`
  `UNIQUE (company_id, name)`
`);`

`CREATE TABLE IF NOT EXISTS nilo.appointments (`
  `id                uuid PRIMARY KEY DEFAULT gen_random_uuid(),`
  `company_id         uuid NOT NULL REFERENCES nilo.companies(id) ON DELETE CASCADE,`
  `patient_id         uuid NOT NULL REFERENCES nilo.patients(id) ON DELETE RESTRICT,`

  `doctor_user_id     uuid REFERENCES nilo.users(id) ON DELETE SET NULL,`
  `appointment_book_id uuid REFERENCES nilo.appointment_books(id) ON DELETE SET NULL,`

  `starts_at          timestamptz NOT NULL,`
  `ends_at            timestamptz NOT NULL,`
  `status             nilo.appointment_status NOT NULL DEFAULT 'pending',`

  `notes              text,`
  `canceled_reason_id uuid REFERENCES nilo.cancellation_reasons(id) ON DELETE SET NULL,`

  `created_by_user_id uuid REFERENCES nilo.users(id) ON DELETE SET NULL,`

  `created_at         timestamptz NOT NULL DEFAULT now(),`
  `updated_at         timestamptz NOT NULL DEFAULT now(),`

  `CHECK (ends_at > starts_at)`
`);`

`CREATE INDEX IF NOT EXISTS idx_appt_company_time ON nilo.appointments(company_id, starts_at);`
`CREATE INDEX IF NOT EXISTS idx_appt_patient_time ON nilo.appointments(patient_id, starts_at DESC);`
`CREATE INDEX IF NOT EXISTS idx_appt_doctor_time ON nilo.appointments(doctor_user_id, starts_at DESC);`
`CREATE INDEX IF NOT EXISTS idx_appt_status ON nilo.appointments(status);`

`CREATE TABLE IF NOT EXISTS nilo.appointment_resources (`
  `appointment_id   uuid NOT NULL REFERENCES nilo.appointments(id) ON DELETE CASCADE,`
  `resource_id      uuid NOT NULL REFERENCES nilo.resources(id) ON DELETE RESTRICT,`
  `created_at       timestamptz NOT NULL DEFAULT now(),`
  `PRIMARY KEY (appointment_id, resource_id)`
`);`

`CREATE INDEX IF NOT EXISTS idx_appt_resources_resource ON nilo.appointment_resources(resource_id);`

`-- =========================================================`
`-- 10) Encounters (Doctor consult workflow)`
`-- =========================================================`

`CREATE TABLE IF NOT EXISTS nilo.encounters (`
  `id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),`
  `appointment_id  uuid NOT NULL UNIQUE REFERENCES nilo.appointments(id) ON DELETE CASCADE,`
  `company_id      uuid NOT NULL REFERENCES nilo.companies(id) ON DELETE CASCADE,`
  `patient_id      uuid NOT NULL REFERENCES nilo.patients(id) ON DELETE RESTRICT,`
  `doctor_user_id  uuid REFERENCES nilo.users(id) ON DELETE SET NULL,`

  `chief_complaint text,`
  `notes           text,`

  `created_at      timestamptz NOT NULL DEFAULT now(),`
  `updated_at      timestamptz NOT NULL DEFAULT now()`
`);`

`CREATE INDEX IF NOT EXISTS idx_encounters_patient ON nilo.encounters(patient_id, created_at DESC);`

`-- Diagnoses applied to encounter`
`CREATE TABLE IF NOT EXISTS nilo.encounter_diagnoses (`
  `encounter_id    uuid NOT NULL REFERENCES nilo.encounters(id) ON DELETE CASCADE,`
  `diagnosis_id    uuid REFERENCES nilo.diagnosis_catalog(id) ON DELETE SET NULL,`
  `diagnosis_text  text, -- allow free text even if catalog entry missing`
  `is_primary      boolean NOT NULL DEFAULT false,`
  `notes           text,`
  `created_at      timestamptz NOT NULL DEFAULT now(),`
  `PRIMARY KEY (encounter_id, diagnosis_id),`
  `CHECK (diagnosis_id IS NOT NULL OR diagnosis_text IS NOT NULL)`
`);`

`-- Prescriptions (treatment)`
`CREATE TABLE IF NOT EXISTS nilo.prescriptions (`
  `id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),`
  `encounter_id    uuid NOT NULL REFERENCES nilo.encounters(id) ON DELETE CASCADE,`
  `company_id      uuid NOT NULL REFERENCES nilo.companies(id) ON DELETE CASCADE,`
  `patient_id      uuid NOT NULL REFERENCES nilo.patients(id) ON DELETE RESTRICT,`

  `medication_id   uuid REFERENCES nilo.medication_catalog(id) ON DELETE SET NULL,`
  `medication_name_free text, -- fallback`

  `dose            numeric(12,4),`
  `unit_id         uuid REFERENCES nilo.measurement_units(id) ON DELETE SET NULL,`
  `frequency_id    uuid REFERENCES nilo.medication_frequencies(id) ON DELETE SET NULL,`
  `schedule_id     uuid REFERENCES nilo.medication_schedules(id) ON DELETE SET NULL,`

  `instructions    text,`
  `start_date      date,`
  `end_date        date,`

  `created_at      timestamptz NOT NULL DEFAULT now(),`
  `updated_at      timestamptz NOT NULL DEFAULT now(),`

  `CHECK (medication_id IS NOT NULL OR medication_name_free IS NOT NULL)`
`);`

`CREATE INDEX IF NOT EXISTS idx_prescriptions_patient ON nilo.prescriptions(patient_id, created_at DESC);`

`-- Exam requests`
`CREATE TABLE IF NOT EXISTS nilo.exam_requests (`
  `id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),`
  `encounter_id    uuid NOT NULL REFERENCES nilo.encounters(id) ON DELETE CASCADE,`
  `patient_id      uuid NOT NULL REFERENCES nilo.patients(id) ON DELETE RESTRICT,`
  `name            text NOT NULL,`
  `notes           text,`
  `requested_at    timestamptz NOT NULL DEFAULT now()`
`);`

`CREATE INDEX IF NOT EXISTS idx_exam_requests_patient ON nilo.exam_requests(patient_id, requested_at DESC);`

`-- Pre-consult exams (captured during appointment)`
`CREATE TABLE IF NOT EXISTS nilo.pre_consult_exams (`
  `id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),`
  `appointment_id  uuid NOT NULL REFERENCES nilo.appointments(id) ON DELETE CASCADE,`
  `patient_id      uuid NOT NULL REFERENCES nilo.patients(id) ON DELETE RESTRICT,`
  `name            text NOT NULL,`
  `result_text     text,`
  `file_url        text,`
  `captured_at     timestamptz NOT NULL DEFAULT now()`
`);`

`CREATE INDEX IF NOT EXISTS idx_pre_consult_exams_patient ON nilo.pre_consult_exams(patient_id, captured_at DESC);`

`-- Adverse events`
`CREATE TABLE IF NOT EXISTS nilo.adverse_events (`
  `id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),`
  `encounter_id    uuid NOT NULL REFERENCES nilo.encounters(id) ON DELETE CASCADE,`
  `patient_id      uuid NOT NULL REFERENCES nilo.patients(id) ON DELETE RESTRICT,`
  `description     text NOT NULL,`
  `occurred_at     timestamptz NOT NULL DEFAULT now()`
`);`

`CREATE INDEX IF NOT EXISTS idx_adverse_events_patient ON nilo.adverse_events(patient_id, occurred_at DESC);`

`-- Adherence answers (optional, driven by adherence_questions catalog)`
`CREATE TABLE IF NOT EXISTS nilo.adherence_responses (`
  `id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),`
  `encounter_id    uuid REFERENCES nilo.encounters(id) ON DELETE CASCADE,`
  `prescription_id uuid REFERENCES nilo.prescriptions(id) ON DELETE CASCADE,`
  `patient_id      uuid NOT NULL REFERENCES nilo.patients(id) ON DELETE RESTRICT,`
  `question_id     uuid NOT NULL REFERENCES nilo.adherence_questions(id) ON DELETE RESTRICT,`
  `answer_bool     boolean,`
  `answer_text     text,`
  `answered_at     timestamptz NOT NULL DEFAULT now()`
`);`

`CREATE INDEX IF NOT EXISTS idx_adherence_patient ON nilo.adherence_responses(patient_id, answered_at DESC);`

`-- =========================================================`
`-- 11) Vital Signs: definitions + per-appointment measurements + config (required/optional/order)`
`-- =========================================================`

`CREATE TABLE IF NOT EXISTS nilo.vital_sign_definitions (`
  `id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),`
  `company_id      uuid NOT NULL REFERENCES nilo.companies(id) ON DELETE CASCADE,`
  `code            text NOT NULL, -- weight, height, bp, temp, hr, spo2, rr, etc.`
  `name            text NOT NULL,`
  `unit_id         uuid REFERENCES nilo.measurement_units(id) ON DELETE SET NULL,`
  `is_active       boolean NOT NULL DEFAULT true,`
  `created_at      timestamptz NOT NULL DEFAULT now(),`
  `updated_at      timestamptz NOT NULL DEFAULT now(),`
  `UNIQUE (company_id, code)`
`);`

`CREATE TABLE IF NOT EXISTS nilo.company_vital_sign_config (`
  `company_id      uuid NOT NULL REFERENCES nilo.companies(id) ON DELETE CASCADE,`
  `vital_sign_id   uuid NOT NULL REFERENCES nilo.vital_sign_definitions(id) ON DELETE CASCADE,`
  `is_required     boolean NOT NULL DEFAULT false,`
  `display_order   int NOT NULL DEFAULT 0,`
  `is_active       boolean NOT NULL DEFAULT true,`
  `updated_at      timestamptz NOT NULL DEFAULT now(),`
  `PRIMARY KEY (company_id, vital_sign_id)`
`);`

`CREATE TABLE IF NOT EXISTS nilo.appointment_vital_signs (`
  `id                uuid PRIMARY KEY DEFAULT gen_random_uuid(),`
  `appointment_id    uuid NOT NULL REFERENCES nilo.appointments(id) ON DELETE CASCADE,`
  `patient_id        uuid NOT NULL REFERENCES nilo.patients(id) ON DELETE RESTRICT,`
  `vital_sign_id     uuid NOT NULL REFERENCES nilo.vital_sign_definitions(id) ON DELETE RESTRICT,`

  `-- keep both: numeric for most, text for BP "120/80" etc.`
  `value_numeric     numeric(14,4),`
  `value_text        text,`

  `measured_at       timestamptz NOT NULL DEFAULT now(),`
  `measured_by_user_id uuid REFERENCES nilo.users(id) ON DELETE SET NULL,`

  `CHECK (value_numeric IS NOT NULL OR value_text IS NOT NULL)`
`);`

`CREATE INDEX IF NOT EXISTS idx_vitals_appt ON nilo.appointment_vital_signs(appointment_id);`
`CREATE INDEX IF NOT EXISTS idx_vitals_patient_time ON nilo.appointment_vital_signs(patient_id, measured_at DESC);`

`-- =========================================================`
`-- 12) Patient current medications (separate from prescriptions)`
`-- =========================================================`

`CREATE TABLE IF NOT EXISTS nilo.patient_current_medications (`
  `id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),`
  `patient_id      uuid NOT NULL REFERENCES nilo.patients(id) ON DELETE CASCADE,`
  `medication_id   uuid REFERENCES nilo.medication_catalog(id) ON DELETE SET NULL,`
  `medication_name_free text,`
  `since_date      date,`
  `reason          text,`
  `notes           text,`
  `created_at      timestamptz NOT NULL DEFAULT now(),`
  `CHECK (medication_id IS NOT NULL OR medication_name_free IS NOT NULL)`
`);`

`CREATE INDEX IF NOT EXISTS idx_patient_current_meds_patient ON nilo.patient_current_medications(patient_id);`

`-- =========================================================`
`-- 13) Helpful triggers (optional)`
`-- Simple updated_at auto-update. If you prefer app-managed timestamps, skip this.`
`-- =========================================================`

`CREATE OR REPLACE FUNCTION nilo.set_updated_at()`
`RETURNS trigger AS $$`
`BEGIN`
  `NEW.updated_at = now();`
  `RETURN NEW;`
`END;`
`$$ LANGUAGE plpgsql;`

`DO $$ BEGIN`
  `CREATE TRIGGER trg_companies_updated_at`
  `BEFORE UPDATE ON nilo.companies`
  `FOR EACH ROW EXECUTE FUNCTION nilo.set_updated_at();`
`EXCEPTION WHEN duplicate_object THEN NULL; END $$;`

`DO $$ BEGIN`
  `CREATE TRIGGER trg_users_updated_at`
  `BEFORE UPDATE ON nilo.users`
  `FOR EACH ROW EXECUTE FUNCTION nilo.set_updated_at();`
`EXCEPTION WHEN duplicate_object THEN NULL; END $$;`

`DO $$ BEGIN`
  `CREATE TRIGGER trg_roles_updated_at`
  `BEFORE UPDATE ON nilo.roles`
  `FOR EACH ROW EXECUTE FUNCTION nilo.set_updated_at();`
`EXCEPTION WHEN duplicate_object THEN NULL; END $$;`

`DO $$ BEGIN`
  `CREATE TRIGGER trg_patients_updated_at`
  `BEFORE UPDATE ON nilo.patients`
  `FOR EACH ROW EXECUTE FUNCTION nilo.set_updated_at();`
`EXCEPTION WHEN duplicate_object THEN NULL; END $$;`

`DO $$ BEGIN`
  `CREATE TRIGGER trg_appts_updated_at`
  `BEFORE UPDATE ON nilo.appointments`
  `FOR EACH ROW EXECUTE FUNCTION nilo.set_updated_at();`
`EXCEPTION WHEN duplicate_object THEN NULL; END $$;`

`DO $$ BEGIN`
  `CREATE TRIGGER trg_encounters_updated_at`
  `BEFORE UPDATE ON nilo.encounters`
  `FOR EACH ROW EXECUTE FUNCTION nilo.set_updated_at();`
`EXCEPTION WHEN duplicate_object THEN NULL; END $$;`

`DO $$ BEGIN`
  `CREATE TRIGGER trg_med_catalog_updated_at`
  `BEFORE UPDATE ON nilo.medication_catalog`
  `FOR EACH ROW EXECUTE FUNCTION nilo.set_updated_at();`
`EXCEPTION WHEN duplicate_object THEN NULL; END $$;`

`DO $$ BEGIN`
  `CREATE TRIGGER trg_dx_catalog_updated_at`
  `BEFORE UPDATE ON nilo.diagnosis_catalog`
  `FOR EACH ROW EXECUTE FUNCTION nilo.set_updated_at();`
`EXCEPTION WHEN duplicate_object THEN NULL; END $$;`

`DO $$ BEGIN`
  `CREATE TRIGGER trg_resource_types_updated_at`
  `BEFORE UPDATE ON nilo.resource_types`
  `FOR EACH ROW EXECUTE FUNCTION nilo.set_updated_at();`
`EXCEPTION WHEN duplicate_object THEN NULL; END $$;`

`DO $$ BEGIN`
  `CREATE TRIGGER trg_resources_updated_at`
  `BEFORE UPDATE ON nilo.resources`
  `FOR EACH ROW EXECUTE FUNCTION nilo.set_updated_at();`
`EXCEPTION WHEN duplicate_object THEN NULL; END $$;`

`DO $$ BEGIN`
  `CREATE TRIGGER trg_vital_defs_updated_at`
  `BEFORE UPDATE ON nilo.vital_sign_definitions`
  `FOR EACH ROW EXECUTE FUNCTION nilo.set_updated_at();`
`EXCEPTION WHEN duplicate_object THEN NULL; END $$;`

`-- =========================================================`
`-- End`
`-- =========================================================`
