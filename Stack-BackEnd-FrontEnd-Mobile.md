# 1. Back-end

## 1.1. Back-end core = node.js + koa.js + TypeScript

@arezvov (https://t.me/arezvov) 1. в более менее крупных проектах у нас TS. В реакте tsx файлы

@kozzlov (https://t.me/kozzlov) 1. express vs koa вопрос давно решен в пользу koa самими разработчиками express. 2.  В общем и целом TS это не самое важное, и  это было чисто идеей, так как упрощает жизнь.

@yabeshan (https://t.me/yabeshan) 1. предлагаю добавить реакт (облегчит саппорт внутри команды и в будущем серверный рендеринг) 2. минусы ТС увеличит порог входа для стажеров (2-3дн) и плохо дружит с реактом

## 1.2. Back-end DB = mongoDB + mongoose

@arezvov (https://t.me/arezvov) 1. не знаю как тс с монгузом дружат, стоит поисследовать

@kozzlov (https://t.me/kozzlov) 1. монго была выбрана, без представления о специфике хранимых данных, 2. есть крутая orientDB, в ней разные типы БД

@dschipunov (https://t.me/dschipunov) 1. предлагаю использовать реляцБД PostgreSQL 2. для проектов подобных нашему обычно используют шаблон в стиле RDBMS as main data store и Redis as fast memory cache

@SergKonoval (https://t.me/SergKonoval) 1. предлагаю использовать Oracle

## 1.3. Back-end API = APOLLO + GraphQL

@dschipunov (https://t.me/dschipunov) 1. предлагаю использовать APOLLO

***

# 2. Front-end

## 1.1. Front-end core = React + Redux + TypeScript

@arezvov (https://t.me/arezvov) 1. в более менее крупных проектах у нас TS. В реакте tsx файлы

## 1.2. Front-end DB = 

@yabeshan (https://t.me/yabeshan) 1. предлагаю прикрутить local storage для работы оффлайн и минимизации запросов на сервер

## 1.3. Front-end API = APOLLO + GraphQL

***

# 2. Mobile

## 1.1. Mobile core = ReactNative + Redux + Expo + TypeScript

@arezvov (https://t.me/arezvov) 1. в более менее крупных проектах у нас TS. В реакте tsx файлы

## 1.2. Mobile DB = 

@yabeshan (https://t.me/yabeshan) 1. предлагаю прикрутить local storage для работы оффлайн и минимизации запросов на сервер

## 1.3. Mobile API = APOLLO + GraphQL
