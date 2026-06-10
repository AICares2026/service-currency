# Copyright The OpenTelemetry Authors
# SPDX-License-Identifier: Apache-2.0
# Copyright 2023 The OpenTelemetry Authors
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
#      http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.

FROM docker.io/library/alpine:3.22.4@sha256:310c62b5e7ca5b08167e4384c68db0fd2905dd9c7493756d356e893909057601 AS builder

RUN apk update && \
    apk add git cmake make g++ grpc-dev protobuf-dev linux-headers

RUN addgroup -S appuser && adduser -S appuser -G appuser

USER appuser

WORKDIR /currency

COPY --chown=appuser:appuser ./src/currency/genproto/CMakeLists.txt genproto/CMakeLists.txt
COPY --chown=appuser:appuser ./src/currency/proto/ proto/

COPY --chown=appuser:appuser ./pb/demo.proto proto/demo.proto

RUN mkdir -p build && cd build \
    && cmake ../genproto \
    && make -j$(nproc || sysctl -n hw.ncpu || echo 1) demo-proto
