# Исправления ESLint и TypeScript

## ✅ Исправленные проблемы

### 1. Замена `any` на конкретные типы

#### `src/app/api/auth/register/route.ts` и `src/app/api/auth/login/route.ts`
```typescript
// ❌ Было
const users: any[] = []

// ✅ Стало
interface User {
  id: number
  email: string
  hashedPassword: string
  userType: string
  createdAt: string
}

const users: User[] = []
```

#### `src/app/api/kyc/register/investor/route.ts`
```typescript
// ❌ Было
const investors: any[] = []

// ✅ Стало
interface Investor {
  id: number
  userId: number
  firstName: string
  lastName: string
  dateOfBirth: string
  phoneNumber: string
  idDocumentType: string
  idDocumentNumber: string
  address: string
  taxNumber?: string
  email: string
  verificationStatus: string
  createdAt: string
  documents: {
    idDocumentFront: ArrayBuffer | null
    idDocumentBack: ArrayBuffer | null
    selfieWithId: ArrayBuffer | null
  }
}

const investors: Investor[] = []
```

#### `src/app/api/kyc/register/business/route.ts`
```typescript
// ❌ Было
const businesses: any[] = []

// ✅ Стало
interface Business {
  id: number
  userId: number
  companyName: string
  registrationNumber: string
  registrationDate: string
  taxNumber: string
  legalAddress: string
  physicalAddress: string
  businessType: string
  industry: string
  directorFirstName: string
  directorLastName: string
  directorDob: string
  directorIdNumber: string
  phoneNumber: string
  email: string
  ownershipStructure?: string
  website?: string
  verificationStatus: string
  createdAt: string
  documents: {
    directorIdDocument: ArrayBuffer | null
    directorSelfie: ArrayBuffer | null
    companyRegistrationCertificate: ArrayBuffer | null
    taxRegistrationCertificate: ArrayBuffer | null
  }
}

const businesses: Business[] = []
```

### 2. Удаление неиспользуемых импортов

#### `src/app/api/web3/create-token/route.ts`
```typescript
// ❌ Было
import { Connection, Keypair, PublicKey, Transaction } from '@solana/web3.js'

// ✅ Стало
import { Connection, Keypair } from '@solana/web3.js'
```

#### `src/app/api/web3/transfer/route.ts`
```typescript
// ❌ Было
import { createTransferInstruction, getAccount } from '@solana/spl-token'

// ✅ Стало
import { createTransferInstruction } from '@solana/spl-token'
```

## 🎯 Результат

- ✅ Все ошибки `@typescript-eslint/no-explicit-any` исправлены
- ✅ Все неиспользуемые импорты удалены
- ✅ Добавлены строгие типы для всех API endpoints
- ✅ Проект готов к деплою на Vercel

## 📝 Оставшиеся предупреждения

Остались только предупреждения CSS в `globals.css`, которые нормальны для Tailwind CSS:
- `@custom-variant` - директива Tailwind
- `@theme` - директива Tailwind
- `@apply` - директива Tailwind

Эти предупреждения не влияют на сборку и являются нормальными для проектов с Tailwind CSS.

## 🚀 Готово к деплою

Проект теперь полностью соответствует требованиям ESLint и TypeScript и готов к деплою на Vercel!
