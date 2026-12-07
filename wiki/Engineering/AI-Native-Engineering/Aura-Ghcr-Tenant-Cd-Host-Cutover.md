---
id: aura-ghcr-tenant-cd-host-cutover
title: "Aura tenant_cd = host apply-ghcr-pin (no Actions kubeconfig)"
status: canonical
owner: km
updated: "2026-12-07"
last_updated: "2026-12-07"
review_after: "2027-03-07"
sources:
  - ticket:a234c488-e094-4754-919c-00dcafcfed42
  - https://github.com/didim-app-team/aura/pull/5
  - wiki/Engineering/Infrastructure-and-DevOps/Tenant-CD-Registry-Missing-Workflow.md
tags: ["Engineering", "Aura", "tenant_cd", "GHCR", "host-driver"]
type: wiki
---

# Aura tenant_cd = host apply-ghcr-pin (no Actions kubeconfig)

Lab/dev k8s는 내부망이라 GitHub 클라우드 러너(`ubuntu-latest`)가 클러스터에 닿지 않는다. self-hosted runner는 채택하지 않음. 따라서 **`AURA_KUBECONFIG` repo secret은 넣지 않는다**(보류·비요구).

## 계약 (SoR)

| 축 | 내용 |
| :--- | :--- |
| `.factory/cd.yaml` | `driver: host` · `script: deploy/scripts/apply-ghcr-pin.sh` · `ref: main` · `image_input: image_tag` · **`workflow:` 키 없음** |
| Actions | `.github/workflows/deploy.yml` **삭제**. `workflow_dispatch`로 클러스터 apply 하지 않음 |
| 진입점 | 서버에서 `bash deploy/scripts/apply-ghcr-pin.sh <git-sha\|sha-short>` + 호스트 `kubectl` (`KUBECONFIG` 예: `/etc/rancher/k3s/k3s.yaml`) |
| 이미지 | GHCR에 있는 `ghcr.io/didim-app-team/aura-*:sha-<short>`만. merge SHA ≠ image tag (images.yml path filter 주의) |
| Pull | ns `aura` `imagePullSecrets: ghcr-pull` |
| 스모크 | 노드에서 `*.svc.cluster.local` 미해석 → Service **ClusterIP** `/healthz` HTTP 200 |

## 운영 규칙

1. factory `tenant-cd`가 `driver: host`이면 `gh workflow run` 하지 말고 호스트 스크립트만 실행.
2. tip-path/`images.yml`만으로 registry workflow 계약을 대체하지 않음 — 축은 [[wiki/Engineering/Infrastructure-and-DevOps/Tenant-CD-Registry-Missing-Workflow.md]].
3. Done 증거 예: `test_apply`/`prod_apply` host pin PASS · rollout image `sha-<short>` · ClusterIP `/healthz` 200 (+ qa/aa 해당 시).

## 증거 (2026-12-07)

- PR [#5](https://github.com/didim-app-team/aura/pull/5) MERGED `fdfe135` — host-driver cutover.
- Lab pin `0c08a52`: aura-gateway `ghcr.io/didim-app-team/aura-gateway:sha-0c08a52` · ClusterIP `10.43.16.51:8080` `/healthz` 200.
- Ticket `a234c488-e094-4754-919c-00dcafcfed42` Done (test/qa/aa/prod 증거).

## Note

티켓에 인용되던 `wiki/aura/ghcr-tenant-cd-cutover.md`는 org-wiki에 **미착륙**이었음(허위 promote `34f0903`). 본 페이지가 canonical.

## Related

- [[wiki/Engineering/Infrastructure-and-DevOps/Tenant-CD-Registry-Missing-Workflow.md]]
- [[wiki/Engineering/Infrastructure-and-DevOps/In-Cluster-Kaniko-Tip-GHCR.md]]
- [[wiki/Engineering/AI-Native-Engineering/Aura-M0-Runtime-Nats-Keda-Fission.md]]
