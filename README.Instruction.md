# 🚀 Полная Шпаргалка Payload CMS

## 📑 Содержание

- [🚀 Полная Шпаргалка Payload CMS](#-полная-шпаргалка-payload-cms)
    - [📑 Содержание](#-содержание)
    - [📁 Структура проекта](#-структура-проекта)
    - [Конфигурация Payload](#конфигурация-payload)
    - [Коллекция Posts](#коллекция-posts)
    - [Коллекция Users](#коллекция-users)
    - [Коллекция Media](#коллекция-media)
    - [Коллекция Categories](#коллекция-categories)
    - [Система Блоков (Page Builder)](#система-блоков-page-builder)
    - [Глобальные настройки сайта](#глобальные-настройки-сайта)
        - [Команды для работы](#команды-для-работы)
- [🚀 Запуск в режиме разработки](#-запуск-в-режиме-разработки)
- [📦 Сборка проекта для продакшена](#-сборка-проекта-для-продакшена)
- [🗂️ Генерация TypeScript типов (ОЧЕНЬ ВАЖНО!)](#️-генерация-typescript-типов-очень-важно)
- [🗃️ Миграции базы данных](#️-миграции-базы-данных)
- [👤 Создание первого пользователя](#-создание-первого-пользователя)
- [🌱 Заполнение тестовыми данными](#-заполнение-тестовыми-данными)
- [🗄️ БАЗА ДАННЫХ - PostgreSQL подключение](#️-база-данных---postgresql-подключение)
- [🔐 PAYLOAD - Секретные ключи](#-payload---секретные-ключи)
- [⚛️ NEXT.JS - Для аутентификации](#️-nextjs---для-аутентификации)
- [🛠️ РЕЖИМ РАЗРАБОТКИ](#️-режим-разработки)

---

## 📁 Структура проекта

src/
├── app/ # Next.js app router
│ └── (payload)/ # Payload админка
├── collections/ # Коллекции Payload
│ ├── Users.ts
│ ├── Posts.ts
│ ├── Media.ts
│ ├── Categories.ts
│ └── Blocks/ # Reusable blocks
├── fields/ # Кастомные поля
│ ├── slug.ts
│ └── seo.ts
├── access/ # Контроль доступа
├── hooks/ # Глобальные хуки
├── utilities/ # Вспомогательные функции
└── payload.config.ts # Главный конфиг

## Конфигурация Payload

```typescript
// payload.config.ts
import { buildConfig } from 'payload/config'
import { postgresAdapter } from '@payloadcms/db-postgres'
import { lexicalEditor } from '@payloadcms/richtext-lexical'
import path from 'path'

// Импортируем коллекции
import { Users } from './collections/Users'
import { Posts } from './collections/Posts'
import { Media } from './collections/Media'
import { Categories } from './collections/Categories'

export default buildConfig({
    // ⚙️ БАЗА ДАННЫХ - Подключение к PostgreSQL
    db: postgresAdapter({
        pool: {
            connectionString: process.env.DATABASE_URI,
        },
        push: true, // Автоматические миграции в development
        migrationDir: path.resolve(__dirname, 'migrations'),
    }),

    // 🎨 РЕДАКТОР - Lexical редактор (более современный чем Slate)
    editor: lexicalEditor({}),

    // 📚 КОЛЛЕКЦИИ - Все коллекции проекта
    collections: [Users, Posts, Media, Categories],

    // 🔐 БЕЗОПАСНОСТЬ - Секретные ключи и CORS
    secret: process.env.PAYLOAD_SECRET,
    cors: [process.env.PAYLOAD_PUBLIC_SERVER_URL || 'http://localhost:3000'].filter(Boolean),
    csrf: [process.env.PAYLOAD_PUBLIC_SERVER_URL || 'http://localhost:3000'].filter(Boolean),

    // 👤 АДМИНКА - Настройки административной панели
    admin: {
        user: Users.slug, // Какая коллекция используется для аутентификации
        meta: {
            titleSuffix: ' - My CMS', // Суффикс в заголовке страницы
            favicon: '/favicon.ico', // Иконка сайта
            ogImage: '/og-image.jpg', // Картинка для соцсетей
        },
    },

    // 🔧 ТИПЫ TYPESCRIPT - Автогенерация типов
    typescript: {
        outputFile: path.resolve(__dirname, 'payload-types.ts'),
    },
})
```

## Коллекция Posts

```typescript
// collections/Posts.ts
import { CollectionConfig } from 'payload/types'

export const Posts: CollectionConfig = {
    // 🆔 Уникальный идентификатор коллекции (используется в URL)
    slug: 'posts',

    // 👤 НАСТРОЙКИ АДМИНКИ - Как отображается в интерфейсе
    admin: {
        useAsTitle: 'title', // Какое поле показывать как заголовок
        defaultColumns: ['title', 'status', 'author', 'publishedAt'], // Колонки в списке
        group: 'Content', // Группировка в левом меню
        preview: (doc) => `/blog/${doc.slug}`, // Preview URL для предпросмотра
    },

    // 🔐 КОНТРОЛЬ ДОСТУПА - Кто что может делать
    access: {
        // 👁️ Кто может читать посты
        read: ({ req: { user } }) => {
            // Админы видят всё
            if (user?.role === 'admin') return true

            // Авторизованные пользователи видят свои посты или опубликованные
            if (user) {
                return {
                    or: [
                        { author: { equals: user.id } }, // Свои посты
                        { status: { equals: 'published' } }, // Опубликованные посты
                    ],
                }
            }

            // Гости видят только опубликованное
            return { status: { equals: 'published' } }
        },

        // ✏️ Кто может создавать посты
        create: ({ req: { user } }) => Boolean(user), // Любой авторизованный

        // 💾 Кто может обновлять посты
        update: ({ req: { user } }) => {
            if (user?.role === 'admin') return true // Админы всё
            return { author: { equals: user?.id } } // Авторы только свои
        },
    },

    // 🏷️ ПОЛЯ КОЛЛЕКЦИИ - Структура данных поста
    fields: [
        {
            type: 'tabs', // ⭐ ТАБЫ - Группируем поля по вкладкам для удобства!
            tabs: [
                {
                    label: 'Content', // 🏷️ Вкладка с основным контентом
                    fields: [
                        // 📝 Заголовок поста
                        {
                            name: 'title',
                            type: 'text',
                            required: true,
                            admin: {
                                placeholder: 'Enter post title...',
                                description: 'Main title that will be displayed',
                            },
                        },

                        // 🔗 Slug (ЧПУ) - автогенерация из заголовка
                        {
                            name: 'slug',
                            type: 'text',
                            required: true,
                            unique: true,
                            admin: {
                                position: 'sidebar',
                                description: 'URL-friendly version of title',
                                readOnly: true, // 🤖 Поле только для чтения - автогенерация
                            },
                            // 🪝 ХУКИ - Автоматическая логика
                            hooks: {
                                beforeValidate: [
                                    async ({ data, operation, value }) => {
                                        // 🤖 Автогенерация slug при создании поста
                                        if (operation === 'create' && !value && data?.title) {
                                            return data.title
                                                .toLowerCase()
                                                .replace(/[^a-z0-9а-яё]+/gi, '-') // Заменяем спецсимволы на дефисы
                                                .replace(/(^-|-$)+/g, '') // Убираем дефисы в начале/конце
                                        }
                                        return value
                                    },
                                ],
                            },
                        },

                        // 📄 Основной контент (Rich Text)
                        {
                            name: 'content',
                            type: 'richText',
                            required: true,
                            admin: {
                                description: 'Main content with full formatting capabilities',
                            },
                        },
                    ],
                },

                {
                    label: 'Metadata', // 🏷️ Вкладка с метаданными
                    fields: [
                        // 🎯 Обложка поста
                        {
                            name: 'coverImage',
                            type: 'upload',
                            relationTo: 'media',
                            required: true,
                            admin: {
                                description: 'Main image for the post (16:9 recommended)',
                            },
                        },

                        // 👤 Автор поста
                        {
                            name: 'author',
                            type: 'relationship', // 🔗 Связь с коллекцией Users
                            relationTo: 'users',
                            required: true,
                            defaultValue: ({ user }) => user?.id, // 🎯 Авто-подстановка текущего пользователя
                        },

                        // 🏷️ Категории
                        {
                            name: 'categories',
                            type: 'relationship',
                            relationTo: 'categories',
                            hasMany: true, // 🎯 Множественный выбор
                        },
                    ],
                },

                {
                    label: 'Settings', // 🏷️ Вкладка с настройками
                    fields: [
                        // 📊 Статус публикации
                        {
                            name: 'status',
                            type: 'select',
                            options: ['draft', 'published'],
                            defaultValue: 'draft',
                            admin: {
                                description: 'Publication status',
                                position: 'sidebar',
                            },
                        },

                        // 📅 Дата публикации
                        {
                            name: 'publishedAt',
                            type: 'date',
                            admin: {
                                description: 'When the post should be published',
                                condition: (data) => data?.status === 'published', // 👻 Показывать только для опубликованных
                            },
                        },
                    ],
                },
            ],
        },
    ],

    // ⚡ ГОЛОБАЛЬНЫЕ ХУКИ КОЛЛЕКЦИИ
    hooks: {
        beforeChange: [
            async ({ data, operation }) => {
                // 🤖 Авто-установка publishedAt при публикации
                if (data?.status === 'published' && !data.publishedAt) {
                    data.publishedAt = new Date().toISOString()
                }

                // 🤖 Авто-генерация slug если пустой
                if (operation === 'create' && data?.title && !data.slug) {
                    data.slug = data.title
                        .toLowerCase()
                        .replace(/[^a-z0-9а-яё]+/gi, '-')
                        .replace(/(^-|-$)+/g, '')
                }

                return data
            },
        ],
    },
}
```

## Коллекция Users

```typescript
// collections/Users.ts
import { CollectionConfig } from 'payload/types'

export const Users: CollectionConfig = {
    slug: 'users',
    auth: true, // 🔐 ВКЛЮЧАЕТ АУТЕНТИФИКАЦИЮ - автоматически добавляет email/password
    admin: {
        useAsTitle: 'email', // 📧 Показывать email как заголовок
    },
    fields: [
        // 👨‍💼 Имя пользователя
        {
            name: 'name',
            type: 'text',
            required: true,
        },

        // 🎭 Роль пользователя в системе
        {
            name: 'role',
            type: 'select',
            options: [
                { label: 'Admin', value: 'admin' }, // 💎 Полный доступ
                { label: 'Editor', value: 'editor' }, // ✏️ Может редактировать всё
                { label: 'Author', value: 'author' }, // 📝 Может редактировать только своё
            ],
            defaultValue: 'author',
            required: true,
        },
    ],
}
```

## Коллекция Media

```typescript
import { CollectionConfig } from 'payload/types'

export const Media: CollectionConfig = {
    slug: 'media',
    upload: {
        staticURL: '/media', // 📁 URL для доступа к медиа
        staticDir: 'media', // 📂 Папка для хранения файлов
        imageSizes: [
            {
                name: 'thumbnail', // 🖼️ Миниатюра 400x300
                width: 400,
                height: 300,
                position: 'centre',
            },
            {
                name: 'card', // 🃏 Размер для карточек 768x400
                width: 768,
                height: 400,
                position: 'centre',
            },
        ],
        adminThumbnail: 'thumbnail', // 👀 Какое изображение показывать в админке
        mimeTypes: ['image/*'], // 📋 Разрешенные типы файлов
    },
    fields: [
        // 🏷️ Alt текст для доступности и SEO
        {
            name: 'alt',
            type: 'text',
            required: true,
        },
    ],
}
```

## Коллекция Categories

```typescript
import { CollectionConfig } from 'payload/types'

export const Categories: CollectionConfig = {
    slug: 'categories',
    admin: {
        useAsTitle: 'name',
        group: 'Content', // 📂 Группировка в меню админки
    },
    fields: [
        // 🏷️ Название категории
        {
            name: 'name',
            type: 'text',
            required: true,
            unique: true, // 🔒 Уникальное название
        },

        // 🔗 Slug для URL
        {
            name: 'slug',
            type: 'text',
            required: true,
            unique: true,
            admin: {
                position: 'sidebar',
            },
            hooks: {
                beforeValidate: [
                    async ({ data }) => {
                        // 🤖 Автогенерация slug из названия
                        if (data?.name && !data.slug) {
                            return data.name
                                .toLowerCase()
                                .replace(/[^a-z0-9]+/g, '-')
                                .replace(/(^-|-$)+/g, '')
                        }
                    },
                ],
            },
        },
    ],
}
```

## Система Блоков (Page Builder)

```typescript
import { CollectionConfig } from 'payload/types'

// 🧩 БЛОК HERO - Верхняя часть страницы
const HeroBlock = {
    slug: 'hero',
    fields: [
        {
            name: 'heading',
            type: 'text',
            required: true,
        },
        {
            name: 'subheading',
            type: 'text',
        },
    ],
}

// 🧩 БЛОК RICH TEXT - Текстовый контент
const RichTextBlock = {
    slug: 'richText',
    fields: [
        {
            name: 'content',
            type: 'richText',
            required: true,
        },
    ],
}

// 📄 КОЛЛЕКЦИЯ СТРАНИЦ С БЛОКАМИ
export const PageBuilder: CollectionConfig = {
    slug: 'pages',
    admin: {
        useAsTitle: 'title',
    },
    fields: [
        {
            name: 'title',
            type: 'text',
            required: true,
        },
        {
            name: 'slug',
            type: 'text',
            required: true,
            unique: true,
        },
        {
            name: 'layout',
            type: 'blocks', // 🎯 СПЕЦИАЛЬНЫЙ ТИП ДЛЯ БЛОКОВ
            blocks: [HeroBlock, RichTextBlock],
            admin: {
                description: 'Build your page using drag & drop blocks',
            },
        },
    ],
}
```

## Глобальные настройки сайта

```typescript
// globals/SiteSettings.ts
import { GlobalConfig } from 'payload/types'

export const SiteSettings: GlobalConfig = {
    slug: 'site-settings',
    label: 'Site Settings',
    admin: {
        group: 'Settings', // 📂 Группа в меню админки
    },
    fields: [
        // 🏠 Основные настройки сайта
        {
            name: 'siteName',
            type: 'text',
            required: true,
        },
        {
            name: 'siteDescription',
            type: 'textarea',
        },
        {
            name: 'logo',
            type: 'upload',
            relationTo: 'media',
        },
    ],
}
```

### Команды для работы

# 🚀 Запуск в режиме разработки

npm run dev

# 📦 Сборка проекта для продакшена

npm run build

# 🗂️ Генерация TypeScript типов (ОЧЕНЬ ВАЖНО!)

npm run payload generate:types

# 🗃️ Миграции базы данных

npm run payload migrate

# 👤 Создание первого пользователя

npm run payload create:user

# 🌱 Заполнение тестовыми данными

npm run seed

🔐 Переменные окружения

# 🗄️ БАЗА ДАННЫХ - PostgreSQL подключение

DATABASE_URI="postgresql://username:password@localhost:5432/database_name"

# 🔐 PAYLOAD - Секретные ключи

PAYLOAD_SECRET="super-secret-key-change-in-production"
PAYLOAD_PUBLIC_SERVER_URL="http://localhost:3000"

# ⚛️ NEXT.JS - Для аутентификации

NEXTAUTH_URL="http://localhost:3000"
NEXTAUTH_SECRET="nextauth-secret-key"

# 🛠️ РЕЖИМ РАЗРАБОТКИ

NODE_ENV="development"

🎯 Быстрый старт за 5 минут

npm install payload @payloadcms/richtext-lexical @payloadcms/db-postgres

💡 Ключевые особенности Payload CMS
✅ Автогенерация slug из заголовка 🪄

✅ Табы для организации полей 📑

✅ Хуки для автоматической логики 🪝

✅ Блоки для гибких страниц 🧱

✅ Глобалы для настроек сайта 🌐

✅ Контроль доступа по ролям 🔐

✅ Rich Text редактор с полным форматирование ✨

✅ Медиа библиотека с ресайзом изображений 🖼️

✅ TypeScript полная поддержка типов 📊
